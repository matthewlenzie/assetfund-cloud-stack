# Lease vs Buy Calculator - Google Sheets Template

## Instructions for Creating in Google Sheets

Create a new Google Sheet to help businesses compare the true cost of leasing versus buying equipment outright or via hire purchase.

---

## Tab 1: Lease vs Buy Comparison

### Header Section

**Row 1:** Title - "Lease vs Buy Calculator - AssetFund.co.uk"
**Row 2:** Subtitle - "Compare the true cost of different financing options"

### Input Section (Rows 4-18)

| Row | Column A | Column B | Column C (Notes) |
|-----|----------|----------|------------------|
| 4 | **ASSET DETAILS** | | |
| 5 | Asset Purchase Price (£) | 100000 | Total cost including VAT |
| 6 | Expected Useful Life (years) | 5 | How long you'll use it |
| 7 | Estimated Residual Value (£) | 20000 | Value at end of useful life |
| 8 | | | |
| 9 | **YOUR BUSINESS** | | |
| 10 | Corporation Tax Rate (%) | 25 | Or marginal income tax rate |
| 11 | Cost of Capital (%) | 8 | Your opportunity cost |
| 12 | Can Use Full AIA? | Yes | Yes/No dropdown |
| 13 | | | |
| 14 | **FINANCE OPTIONS** | | |
| 15 | HP Interest Rate (%) | 7 | Annual rate |
| 16 | HP Term (months) | 60 | |
| 17 | HP Deposit (%) | 10 | |
| 18 | Lease Monthly Payment (£) | 1900 | Quote from lessor |

### Calculations Section (Rows 20-45)

#### Cash Purchase Analysis

| Row | Column A | Column B | Column C |
|-----|----------|----------|----------|
| 20 | **OPTION 1: CASH PURCHASE** | | |
| 21 | Initial Cash Outlay | =B5 | |
| 22 | Tax Relief (AIA) | =IF(B12="Yes",B5*B10/100,B5*0.18*B10/100) | Year 1 |
| 23 | Residual Value Received | =B7 | At end |
| 24 | Net Cash Cost | =B21-B22-B23 | Before opportunity cost |
| 25 | Opportunity Cost (5 years) | =B5*B11/100*B6 | Capital tied up |
| 26 | **Total Cost (Cash)** | =B24+B25 | |

#### Hire Purchase Analysis

| Row | Column A | Column B | Column C |
|-----|----------|----------|----------|
| 28 | **OPTION 2: HIRE PURCHASE** | | |
| 29 | Deposit | =B5*B17/100 | |
| 30 | Amount Financed | =B5-B29 | |
| 31 | Monthly Payment | =PMT(B15/100/12,B16,-B30) | |
| 32 | Total Payments | =B31*B16 | |
| 33 | Total Cost (before tax) | =B29+B32 | |
| 34 | Tax Relief (AIA on asset) | =IF(B12="Yes",B5*B10/100,0) | |
| 35 | Tax Relief (Interest) | =(B32-B30)*B10/100 | On interest portion |
| 36 | Total Tax Relief | =B34+B35 | |
| 37 | Residual Value | =B7 | You own the asset |
| 38 | **Net Cost (HP)** | =B33-B36-B37 | |

#### Lease Analysis

| Row | Column A | Column B | Column C |
|-----|----------|----------|----------|
| 40 | **OPTION 3: LEASE** | | |
| 41 | Monthly Payment | =B18 | |
| 42 | Total Lease Payments | =B41*B16 | Assuming same term |
| 43 | Tax Relief (Rentals) | =B42*B10/100 | Full deduction |
| 44 | Residual Value | 0 | You don't own it |
| 45 | **Net Cost (Lease)** | =B42-B43-B44 | |

### Summary Comparison (Rows 47-55)

| Row | Column A | Column B | Column C | Column D |
|-----|----------|----------|----------|----------|
| 47 | **COMPARISON SUMMARY** | Cash | HP | Lease |
| 48 | Total Cash Outflow | =B21 | =B33 | =B42 |
| 49 | Tax Relief | =B22 | =B36 | =B43 |
| 50 | Residual Value | =B7 | =B37 | 0 |
| 51 | Net Cost | =B26 | =B38 | =B45 |
| 52 | | | | |
| 53 | **BEST OPTION** | =IF(AND(B51<=C51,B51<=D51),"CASH",IF(C51<=D51,"HP","LEASE")) | | |
| 54 | Savings vs Next Best | | | |

---

## Tab 2: Year-by-Year Cash Flow

### Cash Flow Comparison by Year

| Row | A | B | C | D | E |
|-----|---|---|---|---|---|
| 1 | Year | Cash Purchase | Hire Purchase | Lease | Notes |
| 2 | 0 | =-'Comparison'!B5 | =-'Comparison'!B29 | 0 | Initial outlay |
| 3 | 1 | ='Comparison'!B22 | =-'Comparison'!B31*12+'Comparison'!B34 | =-'Comparison'!B41*12+'Comparison'!B43/5 | Tax relief timing |
| 4 | 2 | 0 | =-'Comparison'!B31*12+'Comparison'!B35/5 | =-'Comparison'!B41*12+'Comparison'!B43/5 | |
| 5 | 3 | 0 | =-'Comparison'!B31*12+'Comparison'!B35/5 | =-'Comparison'!B41*12+'Comparison'!B43/5 | |
| 6 | 4 | 0 | =-'Comparison'!B31*12+'Comparison'!B35/5 | =-'Comparison'!B41*12+'Comparison'!B43/5 | |
| 7 | 5 | ='Comparison'!B7 | =-'Comparison'!B31*12+'Comparison'!B35/5+'Comparison'!B37 | =-'Comparison'!B41*12+'Comparison'!B43/5 | Residual value |
| 8 | **Total** | =SUM(B2:B7) | =SUM(C2:C7) | =SUM(D2:D7) | |

---

## Tab 3: Decision Factors

### Qualitative Comparison

| Factor | Cash | HP | Lease |
|--------|------|-----|-------|
| **Ownership** | Immediate | At end of term | Never |
| **Balance Sheet** | Asset + reduced cash | Asset + liability | Off-balance-sheet (usually) |
| **Flexibility** | Complete | Good (can sell) | Limited |
| **Cash Preservation** | Poor | Good | Best |
| **Tax Timing** | AIA Year 1 | AIA Year 1 | Spread over term |
| **Obsolescence Risk** | You bear it | You bear it | Lessor bears it |
| **Maintenance** | Your responsibility | Your responsibility | Often included |

### When to Choose Each Option

**Choose CASH when:**
- You have excess cash earning low returns
- Asset will be used long-term
- You want complete flexibility
- You can benefit from immediate tax relief

**Choose HP when:**
- You want ownership but need to preserve cash
- You can benefit from capital allowances
- Asset has good residual value
- You'll use equipment beyond finance term

**Choose LEASE when:**
- Cash preservation is priority
- Equipment may become obsolete
- You want predictable costs including maintenance
- You prefer to upgrade regularly

---

## Tab 4: Sensitivity Analysis

### How Results Change with Different Assumptions

Create data tables varying:
1. Interest rate (5%, 7%, 9%, 11%)
2. Residual value (0%, 10%, 20%, 30%)
3. Tax rate (19%, 25%, 40%)
4. Useful life (3, 4, 5, 6, 7 years)

### Example Data Table Structure

| | 5% Rate | 7% Rate | 9% Rate | 11% Rate |
|---|---------|---------|---------|----------|
| HP Net Cost | (formula) | (formula) | (formula) | (formula) |

---

## Formatting Recommendations

### Colours
- Headers: #1e3a5f (dark blue) with white text
- Cash Purchase: #e3f2fd (light blue)
- HP: #e8f5e9 (light green)
- Lease: #fff3e0 (light orange)
- Best Option: #4ecdc4 (teal) highlight

### Conditional Formatting
- Highlight lowest net cost in green
- Highlight highest net cost in red
- Add data bars to cash flow comparison

---

## Notes Section

### Important Disclaimer

This calculator provides estimates for comparison purposes only. Actual costs depend on:
- Your specific credit profile and business situation
- Current market interest rates
- Actual lease quotes from providers
- Your tax situation (consult your accountant)

### Get Professional Advice

Contact AssetFund.co.uk for personalised analysis of your lease vs buy decision.

📞 0800 123 4567
📧 hello@assetfund.co.uk
🌐 www.assetfund.co.uk

---

*Calculator provided by AssetFund.co.uk - Specialist Asset Finance Broker*
