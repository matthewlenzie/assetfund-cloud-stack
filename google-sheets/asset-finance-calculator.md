# Asset Finance Calculator - Google Sheets Template

## Instructions for Creating in Google Sheets

Create a new Google Sheet with the following tabs and formulas.

---

## Tab 1: Asset Finance Calculator

### Layout

**Row 1:** Title - "Asset Finance Calculator - AssetFund.co.uk"
**Row 2:** Subtitle - "Calculate your monthly payments and total costs"

### Input Section (Rows 4-12)

| Row | Column A | Column B | Column C (Notes) |
|-----|----------|----------|------------------|
| 4 | **INPUT VALUES** | | |
| 5 | Asset Value (£) | 50000 | Enter total asset cost |
| 6 | Deposit (%) | 10 | Typical: 10-20% |
| 7 | Deposit (£) | =B5*B6/100 | Auto-calculated |
| 8 | Amount to Finance (£) | =B5-B7 | Auto-calculated |
| 9 | Term (months) | 60 | 12-84 months typical |
| 10 | Interest Rate (% APR) | 7.5 | Indicative rate |
| 11 | Finance Type | HP | HP, Finance Lease, or Operating Lease |
| 12 | Balloon Payment (%) | 0 | Optional: reduces monthly payments |

### Results Section (Rows 14-24)

| Row | Column A | Column B | Column C |
|-----|----------|----------|----------|
| 14 | **RESULTS** | | |
| 15 | Monthly Payment (£) | =PMT(B10/100/12,B9,-(B8-B8*B12/100)) | |
| 16 | Balloon Payment (£) | =B8*B12/100 | Due at end of term |
| 17 | Total Payments (£) | =B15*B9+B16 | |
| 18 | Total Interest (£) | =B17-B8 | |
| 19 | Total Cost (incl. deposit) | =B17+B7 | |
| 20 | | | |
| 21 | **TAX INFORMATION** | | |
| 22 | Corporation Tax Rate (%) | 25 | |
| 23 | AIA Tax Relief (if HP) | =IF(B11="HP",B5*B22/100,0) | First year relief |
| 24 | Effective Cost After Tax | =B19-B23 | Assuming full AIA |

### Comparison Table (Rows 26-35)

| Row | Column A | Column B | Column C | Column D |
|-----|----------|----------|----------|----------|
| 26 | **TERM COMPARISON** | 36 months | 48 months | 60 months |
| 27 | Monthly Payment | =PMT($B$10/100/12,36,-($B$8-$B$8*$B$12/100)) | =PMT($B$10/100/12,48,-($B$8-$B$8*$B$12/100)) | =PMT($B$10/100/12,60,-($B$8-$B$8*$B$12/100)) |
| 28 | Total Payments | =B27*36+$B$16 | =C27*48+$B$16 | =D27*60+$B$16 |
| 29 | Total Interest | =B28-$B$8 | =C28-$B$8 | =D28-$B$8 |

---

## Tab 2: Payment Schedule

### Amortisation Table

| Row | A | B | C | D | E | F |
|-----|---|---|---|---|---|---|
| 1 | Month | Opening Balance | Payment | Interest | Principal | Closing Balance |
| 2 | 1 | ='Calculator'!B8 | ='Calculator'!B15 | =B2*'Calculator'!$B$10/100/12 | =C2-D2 | =B2-E2 |
| 3 | 2 | =F2 | ='Calculator'!$B$15 | =B3*'Calculator'!$B$10/100/12 | =C3-D3 | =B3-E3 |
| ... | (continue for all months) | | | | | |

**Formula for row 3 onwards:** Copy row 3 down for the number of months in the term.

---

## Tab 3: Instructions

### How to Use This Calculator

1. **Enter the Asset Value** - The total cost of the equipment you wish to finance

2. **Set Your Deposit** - Typically 10-20%, higher deposits reduce monthly payments

3. **Choose Your Term** - Longer terms mean lower monthly payments but more interest

4. **Enter the Interest Rate** - This is indicative; actual rates depend on your circumstances

5. **Select Finance Type** - HP (Hire Purchase), Finance Lease, or Operating Lease

6. **Optional Balloon** - A final lump sum reduces monthly payments

### Important Notes

- These calculations are indicative only
- Actual rates depend on your credit profile, business strength, and the asset
- Tax benefits shown assume you can use full AIA relief
- Always get a formal quote for accurate figures

### Get an Accurate Quote

Contact AssetFund.co.uk for a personalised quote based on your specific requirements.

📞 0800 123 4567
📧 hello@assetfund.co.uk
🌐 www.assetfund.co.uk

---

## Formatting Suggestions

### Colours
- Header cells: #1e3a5f (dark blue) with white text
- Input cells: Light yellow background (#fff9c4)
- Result cells: Light green background (#c8e6c9)
- Calculation cells: Light grey background (#f5f5f5)

### Number Formatting
- Currency cells: £#,##0.00
- Percentage cells: 0.0%
- Months: 0

### Data Validation
- Deposit %: Between 0 and 50
- Term: Between 12 and 84
- Interest Rate: Between 0 and 30
- Finance Type: Dropdown (HP, Finance Lease, Operating Lease)
- Balloon %: Between 0 and 40

---

## Conditional Formatting

- If Monthly Payment > 20% of typical monthly revenue, highlight in orange (warning)
- If Term > 60 months, add note about longer commitment
- If Balloon > 30%, add note about significant end payment

---

*Calculator provided by AssetFund.co.uk - Specialist Asset Finance Broker*
