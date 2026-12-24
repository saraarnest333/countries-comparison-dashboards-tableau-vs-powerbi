# DAX reference

All measures use the table `'Countries comparision'` and the original column names from the CSV.

Measure count: **23** (plus 2 calculated columns and 3 parameter/picker tables).

## Calculated columns

Prefixed labels (`1. High`, `1. Below 60` ...) are used so the categories sort correctly without a separate sort column.

### Income Group
```DAX
Income Group =
SWITCH(TRUE(),
    ISBLANK('Countries comparision'[GDP - per capita]), "5. Unknown",
    'Countries comparision'[GDP - per capita] >= 30000, "1. High",
    'Countries comparision'[GDP - per capita] >= 10000, "2. Upper-Middle",
    'Countries comparision'[GDP - per capita] >= 3000, "3. Lower-Middle",
    "4. Low")
```

### Life Expectancy Band
```DAX
Life Expectancy Band =
SWITCH(TRUE(),
    ISBLANK('Countries comparision'[Life expectancy at birth(years)]), "5. Unknown",
    'Countries comparision'[Life expectancy at birth(years)] >= 80, "4. 80+",
    'Countries comparision'[Life expectancy at birth(years)] >= 70, "3. 70-79",
    'Countries comparision'[Life expectancy at birth(years)] >= 60, "2. 60-69",
    "1. Below 60")
```

## Parameter and picker tables

`Top N` and `Infant Target` are numeric-range parameters (**Modeling > New parameter**), each with a slicer. `Top N` is equivalent to:

```DAX
Top N = GENERATESERIES(5, 25, 5)
```

### Metric Picker
```DAX
Metric Picker =
DATATABLE(
    "Metric", STRING,
    {
        {"Population"},
        {"GDP"},
        {"GDP Per Capita"},
        {"Life Expectancy"},
        {"Internet Penetration"}
    }
)
```

## KPI measures

Ratios are weighted where a simple average would mislead: life expectancy by population, unemployment by labor force, public debt by GDP.

### Total Population
```DAX
Total Population = SUM('Countries comparision'[Population])
```

### Total GDP
```DAX
Total GDP = SUM('Countries comparision'[GDP])
```

### GDP Per Capita
```DAX
GDP Per Capita =
DIVIDE(
    [Total GDP],
    CALCULATE([Total Population],
        FILTER('Countries comparision', NOT ISBLANK('Countries comparision'[GDP]))))
```

### Avg Life Expectancy
```DAX
Avg Life Expectancy =
DIVIDE(
    SUMX('Countries comparision',
        'Countries comparision'[Life expectancy at birth(years)] * 'Countries comparision'[Population]),
    SUMX(
        FILTER('Countries comparision', NOT ISBLANK('Countries comparision'[Life expectancy at birth(years)])),
        'Countries comparision'[Population]))
```

### Internet Penetration %
```DAX
Internet Penetration % =
DIVIDE(
    SUM('Countries comparision'[Internet users]),
    CALCULATE([Total Population],
        FILTER('Countries comparision', NOT ISBLANK('Countries comparision'[Internet users]))))
```

### Total Trade Volume
```DAX
Total Trade Volume = SUM('Countries comparision'[total trade])
```

### Trade Openness %
```DAX
Trade Openness % = DIVIDE(SUM('Countries comparision'[total trade]), [Total GDP])
```

### Avg Unemployment
```DAX
Avg Unemployment =
DIVIDE(
    SUMX('Countries comparision',
        'Countries comparision'[Unemployment rate(%)] * 'Countries comparision'[Labor force]),
    SUMX(
        FILTER('Countries comparision', NOT ISBLANK('Countries comparision'[Unemployment rate(%)])),
        'Countries comparision'[Labor force])
) / 100
```

### Avg Inflation
```DAX
Avg Inflation = AVERAGE('Countries comparision'[Inflation rate (consumer prices)(%)])
```

### Public Debt % of GDP
```DAX
Public Debt % of GDP =
DIVIDE(
    SUMX(
        FILTER('Countries comparision',
            NOT ISBLANK('Countries comparision'[Public debt(% of GDP)])
                && NOT ISBLANK('Countries comparision'[GDP])),
        'Countries comparision'[Public debt(% of GDP)] * 'Countries comparision'[GDP]),
    SUMX(
        FILTER('Countries comparision',
            NOT ISBLANK('Countries comparision'[Public debt(% of GDP)])
                && NOT ISBLANK('Countries comparision'[GDP])),
        'Countries comparision'[GDP]))
```

### Avg Infant Mortality
```DAX
Avg Infant Mortality =
AVERAGE('Countries comparision'[Infant mortality rate(deaths/1000 live births)])
```

### Natural Increase
```DAX
Natural Increase =
AVERAGE('Countries comparision'[Birth rate(births/1000 population)])
    - AVERAGE('Countries comparision'[Death rate(deaths/1000 population)])
```

## Trade measures

`Trade Balance Top 10` returns BLANK outside the top 10 by absolute value, because a Top N filter cannot be driven by a slider.

### Trade Balance
```DAX
Trade Balance =
SUM('Countries comparision'[Exports]) - SUM('Countries comparision'[Imports])
```

### Trade Balance Top 10
```DAX
Trade Balance Top 10 =
VAR r =
    RANKX(
        ALLSELECTED('Countries comparision'[Country]),
        ABS([Trade Balance]), , DESC, Dense)
RETURN
    IF(r <= 10, [Trade Balance])
```

### Countries in Surplus
```DAX
Countries in Surplus =
COUNTROWS(FILTER(VALUES('Countries comparision'[Country]), [Trade Balance] > 0))
```

### Countries in Deficit
```DAX
Countries in Deficit =
COUNTROWS(FILTER(VALUES('Countries comparision'[Country]), [Trade Balance] < 0))
```

## Interaction measures (Top N, metric picker, gauge)

`Top N Population` returns BLANK outside the top N, and blank categories are dropped from the bar chart. `Countries Meeting Target %` only counts countries that have infant-mortality data (BLANK would otherwise compare as 0 and count as meeting the target).

### Top N Population
```DAX
Top N Population =
VAR r =
    RANKX(
        ALLSELECTED('Countries comparision'[Country]),
        [Total Population], , DESC, Dense)
RETURN
    IF(r <= SELECTEDVALUE('Top N'[Top N], 10), [Total Population])
```

### Selected Metric Value
```DAX
Selected Metric Value =
SWITCH(
    SELECTEDVALUE('Metric Picker'[Metric], "Population"),
    "Population", [Total Population],
    "GDP", [Total GDP],
    "GDP Per Capita", [GDP Per Capita],
    "Life Expectancy", [Avg Life Expectancy],
    "Internet Penetration", [Internet Penetration %]
)
```

### Countries Meeting Target %
```DAX
Countries Meeting Target % =
VAR target = SELECTEDVALUE('Infant Target'[Infant Target], 25)
VAR withData = FILTER(VALUES('Countries comparision'[Country]),
    NOT ISBLANK(CALCULATE(AVERAGE('Countries comparision'[Infant mortality rate(deaths/1000 live births)]))))
RETURN
DIVIDE(
    COUNTROWS(FILTER(withData,
        CALCULATE(AVERAGE('Countries comparision'[Infant mortality rate(deaths/1000 live births)])) <= target)),
    COUNTROWS(withData))
```

## Dynamic title measures

Used in **Format visual > General > Title > fx > Field value**. Subtitles are plain static text.

### Title Map
```DAX
Title Map =
SWITCH(SELECTEDVALUE('Metric Picker'[Metric], "Population"),
    "GDP", "GDP by country (USD)",
    "GDP Per Capita", "GDP per capita by country (USD)",
    "Life Expectancy", "Life expectancy by country (years)",
    "Population", "Population by country",
    "Internet Penetration", "Internet penetration by country",
    "Indicator by country")
```

### Pop Bar Title
```DAX
Pop Bar Title =
"Top " & SELECTEDVALUE('Top N'[Top N], 10) & " countries by population"
```

### Title Gauge
```DAX
Title Gauge =
"Countries with infant mortality at or below " & SELECTEDVALUE('Infant Target'[Infant Target], 25) & " per 1,000"
```

### Title Trade Balance
```DAX
Title Trade Balance =
VAR t =
    ADDCOLUMNS(
        VALUES('Countries comparision'[Country]),
        "@tb", CALCULATE(SUM('Countries comparision'[Exports]) - SUM('Countries comparision'[Imports]))
    )
VAR s = COUNTROWS(FILTER(t, [@tb] > 0))
VAR d = COUNTROWS(FILTER(t, [@tb] < 0))
RETURN
"Trade balance: " & s & " countries in surplus, " & d & " in deficit"
```
