# DAX Function Reference

Complete syntax reference organized by category.

## Table of Contents

1. [Aggregation Functions](#aggregation-functions)
2. [Iterator Functions (X Functions)](#iterator-functions)
3. [Filter Functions](#filter-functions)
4. [Time Intelligence](#time-intelligence)
5. [Logical Functions](#logical-functions)
6. [Text Functions](#text-functions)
7. [Math Functions](#math-functions)
8. [Table Functions](#table-functions)
9. [Relationship Functions](#relationship-functions)

---

## Aggregation Functions

### SUM / AVERAGE / MIN / MAX
```dax
SUM(<column>)
AVERAGE(<column>)
MIN(<column>)
MAX(<column>)
```

### COUNT / COUNTA / COUNTBLANK / COUNTROWS
```dax
COUNT(<column>)           -- Counts numbers only
COUNTA(<column>)          -- Counts non-blank values
COUNTBLANK(<column>)      -- Counts blank values
COUNTROWS(<table>)        -- Counts rows in table
```

### DISTINCTCOUNT
```dax
DISTINCTCOUNT(<column>)   -- Counts unique values (includes BLANK as one value)
```

---

## Iterator Functions

Iterate row-by-row, evaluate expression per row, aggregate results.

### SUMX / AVERAGEX / COUNTX / MINX / MAXX
```dax
SUMX(<table>, <expression>)
AVERAGEX(<table>, <expression>)
COUNTX(<table>, <expression>)
MINX(<table>, <expression>)
MAXX(<table>, <expression>)
```

**Example**:
```dax
Revenue := SUMX(Sales, Sales[Quantity] * Sales[UnitPrice])
```

### RANKX
```dax
RANKX(<table>, <expression> [, <value>] [, <order>] [, <ties>])
```
- `<order>`: DESC (default) or ASC
- `<ties>`: SKIP (default, 1,2,2,4) or DENSE (1,2,2,3)

**Example**:
```dax
Product Rank := RANKX(ALL(Products), [Total Sales], , DESC, DENSE)
```

### PRODUCTX
```dax
PRODUCTX(<table>, <expression>)  -- Multiplies all values
```

---

## Filter Functions

### CALCULATE / CALCULATETABLE
```dax
CALCULATE(<expression>, <filter1>, <filter2>, ...)
CALCULATETABLE(<table_expression>, <filter1>, <filter2>, ...)
```

**Filter types**:
- Boolean: `Products[Color] = "Red"` (converted to table filter internally)
- Table: `FILTER(Products, Products[Price] > 100)`

### ALL / ALLEXCEPT / ALLSELECTED
```dax
ALL(<table_or_column>)                    -- Removes all filters
ALLEXCEPT(<table>, <column1>, ...)        -- Removes filters except specified columns
ALLSELECTED(<table_or_column>)            -- Removes visual filters, keeps slicer selections
```

**Example**:
```dax
Pct of Total := DIVIDE([Sales], CALCULATE([Sales], ALL(Products)))
```

### REMOVEFILTERS
```dax
REMOVEFILTERS(<table_or_column>)          -- Alias for ALL, clearer intent
```

### FILTER
```dax
FILTER(<table>, <condition>)              -- Returns filtered table
```

**Use in CALCULATE when filtering requires measures**:
```dax
High Value Sales := CALCULATE([Sales], FILTER(ALL(Products), [Product Sales] > 10000))
```

### KEEPFILTERS
```dax
KEEPFILTERS(<filter_expression>)          -- Intersects with existing filter instead of replacing
```

### VALUES / DISTINCT
```dax
VALUES(<column>)    -- Unique values including blank row from invalid relationships
DISTINCT(<column>)  -- Unique values excluding blank row
```

### SELECTEDVALUE
```dax
SELECTEDVALUE(<column> [, <alternate_result>])
```
Returns single value if exactly one selected, otherwise alternate result.

### HASONEVALUE / HASONEFILTER
```dax
HASONEVALUE(<column>)   -- TRUE if exactly one value in filter context
HASONEFILTER(<column>)  -- TRUE if exactly one direct filter on column
```

### ISFILTERED / ISCROSSFILTERED
```dax
ISFILTERED(<column>)        -- TRUE if column has direct filter
ISCROSSFILTERED(<column>)   -- TRUE if column filtered directly or via relationship
```

### ISINSCOPE
```dax
ISINSCOPE(<column>)         -- TRUE if column is level of grouping in visual
```

---

## Time Intelligence

**Requires**: Proper date table with contiguous dates, marked as date table.

### Period Shifting

```dax
DATEADD(<dates>, <number_of_intervals>, <interval>)
-- Interval: DAY, MONTH, QUARTER, YEAR
```

**Example**:
```dax
Sales LY := CALCULATE([Sales], DATEADD('Date'[Date], -1, YEAR))
```

### Same Period Last Year
```dax
SAMEPERIODLASTYEAR(<dates>)    -- Equivalent to DATEADD(..., -1, YEAR)
```

### Parallel Period
```dax
PARALLELPERIOD(<dates>, <number_of_intervals>, <interval>)
-- Returns COMPLETE periods (unlike DATEADD which preserves partial periods)
```

### Period-to-Date
```dax
TOTALYTD(<expression>, <dates> [, <filter>] [, <year_end_date>])
TOTALQTD(<expression>, <dates> [, <filter>])
TOTALMTD(<expression>, <dates> [, <filter>])
```

**Fiscal year example**:
```dax
Fiscal YTD := TOTALYTD([Sales], 'Date'[Date], , "6/30")
```

### Date Tables
```dax
DATESYTD(<dates> [, <year_end_date>])   -- Returns YTD dates
DATESQTD(<dates>)                        -- Returns QTD dates
DATESMTD(<dates>)                        -- Returns MTD dates
```

### Custom Ranges
```dax
DATESBETWEEN(<dates>, <start_date>, <end_date>)
DATESINPERIOD(<dates>, <start_date>, <number_of_intervals>, <interval>)
```

**Rolling 12 months**:
```dax
Rolling 12M := CALCULATE([Sales], DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -12, MONTH))
```

### Previous/Next Periods
```dax
PREVIOUSMONTH(<dates>)  / NEXTMONTH(<dates>)
PREVIOUSQUARTER(<dates>) / NEXTQUARTER(<dates>)
PREVIOUSYEAR(<dates>)   / NEXTYEAR(<dates>)
PREVIOUSDAY(<dates>)    / NEXTDAY(<dates>)
```

### Opening/Closing Balance
```dax
OPENINGBALANCEMONTH(<expression>, <dates> [, <filter>])
CLOSINGBALANCEMONTH(<expression>, <dates> [, <filter>])
OPENINGBALANCEQUARTER(<expression>, <dates> [, <filter>])
CLOSINGBALANCEQUARTER(<expression>, <dates> [, <filter>])
OPENINGBALANCEYEAR(<expression>, <dates> [, <filter>] [, <year_end_date>])
CLOSINGBALANCEYEAR(<expression>, <dates> [, <filter>] [, <year_end_date>])
```

### First/Last Date
```dax
FIRSTDATE(<dates>)
LASTDATE(<dates>)
FIRSTNONBLANK(<column>, <expression>)
LASTNONBLANK(<column>, <expression>)
```

---

## Logical Functions

### IF
```dax
IF(<condition>, <value_if_true> [, <value_if_false>])
```

### SWITCH
```dax
SWITCH(<expression>, <value1>, <result1>, <value2>, <result2>, ... [, <else>])
```

**SWITCH TRUE pattern**:
```dax
Segment := SWITCH(
    TRUE(),
    [Sales] > 100000, "Enterprise",
    [Sales] > 10000, "Medium",
    "Small"
)
```

### AND / OR / NOT
```dax
AND(<condition1>, <condition2>)   -- Also: <condition1> && <condition2>
OR(<condition1>, <condition2>)    -- Also: <condition1> || <condition2>
NOT(<condition>)
```

### IFERROR / ISERROR
```dax
IFERROR(<expression>, <value_if_error>)
ISERROR(<expression>)
```

### ISBLANK / BLANK
```dax
ISBLANK(<expression>)
BLANK()                           -- Returns blank value
```

### COALESCE
```dax
COALESCE(<expression1>, <expression2>, ...)  -- Returns first non-blank
```

### TRUE / FALSE
```dax
TRUE()
FALSE()
```

---

## Text Functions

### CONCATENATE / CONCATENATEX
```dax
CONCATENATE(<text1>, <text2>)
CONCATENATEX(<table>, <expression> [, <delimiter>] [, <order_by>] [, <order>])
```

### FORMAT
```dax
FORMAT(<value>, <format_string>)
```

Common formats:
- `"$#,##0.00"` - Currency
- `"0.00%"` - Percentage
- `"MMMM DD, YYYY"` - Date
- `"#,##0"` - Number with thousands

### LEFT / RIGHT / MID
```dax
LEFT(<text>, <num_chars>)
RIGHT(<text>, <num_chars>)
MID(<text>, <start_position>, <num_chars>)
```

### LEN / UPPER / LOWER / TRIM
```dax
LEN(<text>)
UPPER(<text>)
LOWER(<text>)
TRIM(<text>)           -- Removes leading/trailing spaces
```

### SUBSTITUTE / REPLACE
```dax
SUBSTITUTE(<text>, <old_text>, <new_text> [, <instance_num>])
REPLACE(<old_text>, <start_position>, <num_chars>, <new_text>)
```

### FIND / SEARCH
```dax
FIND(<find_text>, <within_text> [, <start_position>] [, <not_found_value>])
SEARCH(<find_text>, <within_text> [, <start_position>] [, <not_found_value>])
-- SEARCH is case-insensitive; FIND is case-sensitive
```

### CONTAINSSTRING
```dax
CONTAINSSTRING(<within_text>, <find_text>)        -- Case-insensitive
CONTAINSSTRINGEXACT(<within_text>, <find_text>)   -- Case-sensitive
```

---

## Math Functions

### DIVIDE
```dax
DIVIDE(<numerator>, <denominator> [, <alternate_result>])
-- Handles division by zero; default alternate is BLANK
```

### ROUND / ROUNDUP / ROUNDDOWN
```dax
ROUND(<number>, <num_digits>)
ROUNDUP(<number>, <num_digits>)
ROUNDDOWN(<number>, <num_digits>)
```

### INT / TRUNC
```dax
INT(<number>)      -- Rounds down to nearest integer
TRUNC(<number>)    -- Truncates to integer
```

### ABS / SIGN
```dax
ABS(<number>)      -- Absolute value
SIGN(<number>)     -- Returns -1, 0, or 1
```

### MOD / QUOTIENT
```dax
MOD(<number>, <divisor>)      -- Remainder
QUOTIENT(<numerator>, <denominator>)  -- Integer division
```

### POWER / SQRT / LOG
```dax
POWER(<number>, <power>)
SQRT(<number>)
LOG(<number> [, <base>])      -- Default base is 10
LOG10(<number>)
LN(<number>)                  -- Natural log
```

---

## Table Functions

### SUMMARIZE
```dax
SUMMARIZE(<table>, <group_by_column1>, ... [, <name>, <expression>] ...)
```

### SUMMARIZECOLUMNS
```dax
SUMMARIZECOLUMNS(<group_by_column1>, ... [, <filter_table>] ..., <name>, <expression> ...)
-- More powerful than SUMMARIZE; auto-excludes rows where all measures are BLANK
```

### ADDCOLUMNS
```dax
ADDCOLUMNS(<table>, <name>, <expression> ...)
```

### SELECTCOLUMNS
```dax
SELECTCOLUMNS(<table>, <name>, <expression> ...)
```

### TOPN
```dax
TOPN(<n>, <table> [, <order_by_expression>] [, <order>] ...)
```

### GENERATE / GENERATEALL
```dax
GENERATE(<table1>, <table2_expression>)     -- Cross join, skips blank rows
GENERATEALL(<table1>, <table2_expression>)  -- Cross join, keeps blank rows
```

### UNION / INTERSECT / EXCEPT
```dax
UNION(<table1>, <table2> ...)      -- Combines tables (removes duplicates)
INTERSECT(<table1>, <table2>)       -- Rows in both tables
EXCEPT(<table1>, <table2>)          -- Rows in table1 not in table2
```

### ROW
```dax
ROW(<name>, <expression> ...)       -- Creates single-row table
```

### DATATABLE
```dax
DATATABLE(<name>, <type>, <name>, <type>, ..., {{<value1>, <value2>}, ...})
```

---

## Relationship Functions

### RELATED
```dax
RELATED(<column>)    -- Gets value from related table (many-to-one direction)
```
Use in row context to fetch from dimension table.

### RELATEDTABLE
```dax
RELATEDTABLE(<table>)  -- Returns all related rows (one-to-many direction)
```

### USERELATIONSHIP
```dax
USERELATIONSHIP(<column1>, <column2>)  -- Activates inactive relationship
```

**Example**:
```dax
Shipped := CALCULATE([Sales], USERELATIONSHIP(Sales[ShipDate], 'Date'[Date]))
```

### CROSSFILTER
```dax
CROSSFILTER(<column1>, <column2>, <direction>)
-- Direction: NONE, ONEWAY, BOTH
```

### TREATAS
```dax
TREATAS(<table_expression>, <column1>, <column2>, ...)
-- Creates virtual relationship
```

**Example**:
```dax
Sales for Colors := CALCULATE(
    [Total Sales],
    TREATAS(VALUES(ColorFilter[Color]), Products[Color])
)
```

---

## Parent-Child Hierarchy Functions

### PATH
```dax
PATH(<ID_column>, <parent_column>)
-- Returns pipe-delimited path: "1|23|456"
```

### PATHITEM
```dax
PATHITEM(<path>, <position> [, <type>])
-- Position is 1-based; type: TEXT (default) or INTEGER
```

### PATHLENGTH
```dax
PATHLENGTH(<path>)
```

### PATHCONTAINS
```dax
PATHCONTAINS(<path>, <item>)
```

**Flatten hierarchy example**:
```dax
Level1 = PATHITEM(Entity[Path], 1, INTEGER)
Level2 = PATHITEM(Entity[Path], 2, INTEGER)
```
