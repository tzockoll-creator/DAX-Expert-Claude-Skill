# DAX Power Pivot Skill

A Claude skill for expert DAX formula writing and Power Pivot data modeling in Excel.

## What This Skill Does

When loaded, Claude becomes a DAX expert capable of:

- Writing measures and calculated columns
- Time intelligence (YoY, YTD, MoM, rolling averages)
- Sales analytics, margin calculations, rankings
- Budget variance analysis
- Advanced patterns (virtual relationships, semi-additive measures, parent-child hierarchies)

## Installation

### For Cowork

1. Download `dax-power-pivot.skill`
2. Upload to Cowork via Settings → Skills

### Manual Installation

Copy the `dax-power-pivot/` folder to your skills directory.

## Usage

Once loaded, ask Claude to write DAX formulas:

> "Write me a YoY growth measure"

> "Create a rolling 3-month average"

> "I need a ranking by product within each region"

Claude will provide ready-to-paste DAX code formatted for Power Pivot.

## Included Files

```
dax-power-pivot/
├── SKILL.md                    # Core skill (concepts, common patterns)
└── references/
    ├── functions.md            # Complete DAX function reference
    └── advanced.md             # Advanced patterns
```

## Test Data

`test-data/dax_test_flat.xlsx` contains 300 sample sales records for testing:

- 16 columns (OrderID, OrderDate, Year, Quarter, Month, Customer, Product, etc.)
- Date range: Jan 2025 - Dec 2026
- 10 products, 10 customers, 4 regions, 3 segments

Load it into Power Pivot and try building measures.

## Example Measures

```dax
// Total Revenue
Total Revenue := SUMX(SalesData, SalesData[Quantity] * SalesData[UnitPrice])

// Gross Margin %
Gross Margin % := 
VAR Revenue = [Total Revenue]
VAR Cost = SUMX(SalesData, SalesData[Quantity] * SalesData[UnitCost])
RETURN DIVIDE(Revenue - Cost, Revenue, 0)

// YoY Growth
YoY Growth % := 
VAR CurrentSales = [Total Revenue]
VAR PriorSales = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(SalesData[OrderDate]))
RETURN DIVIDE(CurrentSales - PriorSales, PriorSales, 0)
```

## License

MIT License - see [LICENSE](LICENSE)
