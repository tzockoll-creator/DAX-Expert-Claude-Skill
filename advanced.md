# Advanced DAX Patterns

Complex patterns for expert-level analysis.

## Table of Contents

1. [Virtual Relationships with TREATAS](#virtual-relationships-with-treatas)
2. [Semi-Additive Measures](#semi-additive-measures)
3. [Parent-Child Hierarchies](#parent-child-hierarchies)
4. [Custom Fiscal Calendars](#custom-fiscal-calendars)
5. [Dynamic Segmentation](#dynamic-segmentation)
6. [Dynamic Measure Selection](#dynamic-measure-selection)
7. [Many-to-Many Relationships](#many-to-many-relationships)
8. [Basket Analysis](#basket-analysis)
9. [New vs Returning Customers](#new-vs-returning-customers)
10. [Pareto Analysis](#pareto-analysis)

---

## Virtual Relationships with TREATAS

Create relationships at calculation time without physical model connections.

### Single Column
```dax
Filtered Sales := CALCULATE(
    [Total Sales],
    TREATAS(VALUES(Filter[ProductKey]), Sales[ProductKey])
)
```

### Multiple Columns
```dax
Filtered Measure := CALCULATE(
    [Target Measure],
    TREATAS(
        SUMMARIZE(LookupTable, LookupTable[Key1], LookupTable[Key2]),
        TargetTable[Key1],
        TargetTable[Key2]
    )
)
```

### Hardcoded Values
```dax
Selected Colors := CALCULATE(
    [Total Sales],
    TREATAS({"Red", "Blue", "Green"}, Products[Color])
)
```

**Performance**: TREATAS > INTERSECT > FILTER/CONTAINS

---

## Semi-Additive Measures

For balances and snapshots that shouldn't sum across time.

### Last Date with Data
```dax
Balance := CALCULATE(
    SUM(Balances[Balance]),
    LASTNONBLANK('Date'[Date], CALCULATE(SUM(Balances[Balance])))
)
```

### Closing Balance by Period
```dax
Month End Balance := CLOSINGBALANCEMONTH([Balance], 'Date'[Date])
Quarter End Balance := CLOSINGBALANCEQUARTER([Balance], 'Date'[Date])
Year End Balance := CLOSINGBALANCEYEAR([Balance], 'Date'[Date])
```

### Last Balance Per Entity (Varying Dates)
```dax
Balance by Entity := 
VAR MaxDate = MAX('Date'[Date])
VAR LastDates = 
    ADDCOLUMNS(
        CALCULATETABLE(VALUES(Balances[Entity]), ALL('Date')),
        "LastDay", CALCULATE(MAX(Balances[Date]), ALL('Date'), 'Date'[Date] <= MaxDate)
    )
VAR LastDatesWithLineage = TREATAS(LastDates, Balances[Entity], 'Date'[Date])
RETURN CALCULATE(SUM(Balances[Balance]), LastDatesWithLineage)
```

### Average Daily Balance
```dax
Avg Daily Balance := 
AVERAGEX(
    VALUES('Date'[Date]),
    CALCULATE([Balance])
)
```

---

## Parent-Child Hierarchies

Flatten recursive structures (org charts, chart of accounts).

### Generate Path Column (Calculated Column)
```dax
EntityPath = PATH(Entity[EntityKey], Entity[ParentEntityKey])
-- Output: "1|23|456|7890"
```

### Hierarchy Depth
```dax
HierarchyDepth = PATHLENGTH(Entity[EntityPath])
```

### Flatten to Levels (Calculated Columns)
```dax
Level1Key = PATHITEM(Entity[EntityPath], 1, INTEGER)
Level2Key = PATHITEM(Entity[EntityPath], 2, INTEGER)
Level3Key = PATHITEM(Entity[EntityPath], 3, INTEGER)

Level1Name = LOOKUPVALUE(Entity[EntityName], Entity[EntityKey], Entity[Level1Key])
Level2Name = LOOKUPVALUE(Entity[EntityName], Entity[EntityKey], Entity[Level2Key])
Level3Name = LOOKUPVALUE(Entity[EntityName], Entity[EntityKey], Entity[Level3Key])
```

### Aggregate Including Descendants
```dax
Total with Descendants := 
SUMX(
    FILTER(
        ALL(Entity),
        PATHCONTAINS(Entity[EntityPath], SELECTEDVALUE(Entity[EntityKey]))
    ),
    [Amount]
)
```

---

## Custom Fiscal Calendars

When fiscal years don't align with calendar years.

### Fiscal YTD Without Built-in Functions
```dax
Fiscal YTD := 
VAR CurrentFiscalYear = MAX('Date'[Fiscal Year])
VAR MaxDayOfYear = MAX('Date'[Day of Fiscal Year])
RETURN CALCULATE(
    [Total Sales],
    FILTER(
        ALL('Date'),
        'Date'[Fiscal Year] = CurrentFiscalYear
            && 'Date'[Day of Fiscal Year] <= MaxDayOfYear
    )
)
```

### Prior Fiscal Year Same Period
```dax
Fiscal PY := 
VAR CurrentFiscalYear = MAX('Date'[Fiscal Year])
VAR CurrentDaysOfYear = VALUES('Date'[Day of Fiscal Year])
RETURN CALCULATE(
    [Total Sales],
    FILTER(
        ALL('Date'),
        'Date'[Fiscal Year] = CurrentFiscalYear - 1
            && 'Date'[Day of Fiscal Year] IN CurrentDaysOfYear
    )
)
```

### 4-4-5 Retail Calendar Pattern
Create date table with Week Number (1-52), Period (1-12), and sequential Day Number. Use Day Number for period-over-period comparisons.

---

## Dynamic Segmentation

Classify entities based on measure values at query time.

### Disconnected Segment Table
```
Segment | Min Sales | Max Sales
--------|-----------|----------
Low     | 0         | 1000
Medium  | 1000      | 10000
High    | 10000     | 999999999
```

### Customers in Segment
```dax
Customers in Segment := 
VAR CustomersInSegment =
    FILTER(
        ALL(Customer[CustomerKey]),
        VAR CustomerSales = CALCULATE([Total Sales])
        VAR MinSales = MIN(Segments[Min Sales])
        VAR MaxSales = MAX(Segments[Max Sales])
        RETURN CustomerSales >= MinSales && CustomerSales < MaxSales
    )
RETURN
    CALCULATE(COUNTROWS(Customer), KEEPFILTERS(CustomersInSegment))
```

### Sales by Segment
```dax
Sales by Segment := 
VAR CustomersInSegment =
    FILTER(
        ALL(Customer[CustomerKey]),
        VAR CustomerSales = CALCULATE([Total Sales])
        VAR MinSales = MIN(Segments[Min Sales])
        VAR MaxSales = MAX(Segments[Max Sales])
        RETURN CustomerSales >= MinSales && CustomerSales < MaxSales
    )
RETURN
    CALCULATE([Total Sales], KEEPFILTERS(CustomersInSegment))
```

---

## Dynamic Measure Selection

Single visual showing different measures based on slicer.

### Disconnected Measure Table
```dax
MeasureSelection = DATATABLE(
    "Measure Name", STRING,
    "MeasureID", INTEGER,
    {
        {"Total Sales", 1},
        {"Total Profit", 2},
        {"Units Sold", 3},
        {"Avg Order Value", 4}
    }
)
```

### Dynamic Measure
```dax
Selected Measure := 
SWITCH(
    SELECTEDVALUE(MeasureSelection[MeasureID], 1),
    1, [Total Sales],
    2, [Total Profit],
    3, [Units Sold],
    4, [Avg Order Value],
    [Total Sales]
)
```

---

## Many-to-Many Relationships

Bridge tables connect entities with multiple associations.

### Pattern: Products to Categories (Many-to-Many via Bridge)
```
Products --> ProductCategoryBridge <-- Categories
```

### Sales by Category (Through Bridge)
```dax
Sales by Category := 
CALCULATE(
    [Total Sales],
    ProductCategoryBridge
)
```

### Count Products in Multiple Categories
```dax
Products in Category := 
CALCULATE(
    DISTINCTCOUNT(ProductCategoryBridge[ProductKey]),
    ProductCategoryBridge
)
```

---

## Basket Analysis

Analyze products purchased together.

### Customers Who Bought Product A
```dax
Customers Bought A := 
CALCULATE(
    DISTINCTCOUNT(Sales[CustomerID]),
    Products[Product] = "Product A"
)
```

### Customers Who Bought A and B
```dax
Customers Bought Both := 
VAR CustomersA = 
    CALCULATETABLE(VALUES(Sales[CustomerID]), Products[Product] = "Product A")
VAR CustomersB = 
    CALCULATETABLE(VALUES(Sales[CustomerID]), Products[Product] = "Product B")
RETURN COUNTROWS(INTERSECT(CustomersA, CustomersB))
```

### Affinity Percentage
```dax
Affinity % := DIVIDE([Customers Bought Both], [Customers Bought A], 0)
```

---

## New vs Returning Customers

Track customer acquisition and retention.

### First Purchase Date (Calculated Column on Customer)
```dax
FirstPurchase = CALCULATE(MIN(Sales[OrderDate]), ALLEXCEPT(Sales, Sales[CustomerID]))
```

### New Customers in Period
```dax
New Customers := 
COUNTROWS(
    FILTER(
        VALUES(Customer[CustomerID]),
        CALCULATE(MIN(Sales[OrderDate])) = MAX('Date'[Date])
    )
)
```

### Returning Customers
```dax
Returning Customers := 
COUNTROWS(
    FILTER(
        VALUES(Customer[CustomerID]),
        CALCULATE(MIN(Sales[OrderDate])) < MIN('Date'[Date])
    )
)
```

### New Customer Revenue
```dax
New Customer Revenue := 
SUMX(
    FILTER(
        VALUES(Customer[CustomerID]),
        VAR FirstOrder = CALCULATE(MIN(Sales[OrderDate]))
        VAR PeriodStart = MIN('Date'[Date])
        VAR PeriodEnd = MAX('Date'[Date])
        RETURN FirstOrder >= PeriodStart && FirstOrder <= PeriodEnd
    ),
    CALCULATE([Total Sales])
)
```

---

## Pareto Analysis

80/20 rule - identify top contributors.

### Running Total Percentage
```dax
Running Pct := 
VAR CurrentSales = [Total Sales]
VAR AllProductSales = 
    ADDCOLUMNS(
        ALLSELECTED(Products[ProductName]),
        "ProdSales", CALCULATE([Total Sales])
    )
VAR CumulativeSales = 
    SUMX(
        FILTER(AllProductSales, [ProdSales] >= CurrentSales),
        [ProdSales]
    )
VAR TotalSales = SUMX(AllProductSales, [ProdSales])
RETURN DIVIDE(CumulativeSales, TotalSales)
```

### ABC Classification
```dax
ABC Class := 
SWITCH(
    TRUE(),
    [Running Pct] <= 0.7, "A",
    [Running Pct] <= 0.9, "B",
    "C"
)
```

---

## Performance Tips for Advanced Patterns

1. **TREATAS over FILTER** for virtual relationships
2. **Variables** to compute expressions once
3. **Avoid FILTER with measures** when column filter suffices
4. **SUMMARIZECOLUMNS** over SUMMARIZE in most cases
5. **Test with DAX Studio** connected to Excel for query timing
6. **Reduce cardinality** in segmentation tables
