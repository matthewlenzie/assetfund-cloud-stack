# Monthly Payment Calculator - Google Sheets Template

## Instructions for Creating in Google Sheets

A simple, user-friendly calculator for quick monthly payment estimates across different asset values and terms.

---

## Tab 1: Quick Payment Calculator

### Header

**Row 1:** Title - "Monthly Payment Calculator - AssetFund.co.uk"
**Row 2:** Subtitle - "Quick estimates for your asset finance payments"

### Simple Calculator (Rows 4-15)

| Row | Column A | Column B | Column C |
|-----|----------|----------|----------|
| 4 | **ENTER YOUR DETAILS** | | |
| 5 | | | |
| 6 | What's the asset value? | £75,000 | (enter your amount) |
| 7 | What deposit can you put down? | 10% | (typically 10-20%) |
| 8 | How long do you want to pay? | 48 months | (12-84 months) |
| 9 | | | |
| 10 | **YOUR ESTIMATED PAYMENT** | | |
| 11 | | | |
| 12 | Monthly Payment | =TEXT(PMT(0.075/12,B8,-(B6*(1-B7))),"£#,##0") | per month |
| 13 | | | |
| 14 | Total to Repay | =TEXT(PMT(0.075/12,B8,-(B6*(1-B7)))*B8+B6*B7,"£#,##0") | |
| 15 | Your Deposit | =TEXT(B6*B7,"£#,##0") | |

### Visual Payment Guide (Rows 18-30)

| Row | Column A | Column B | Column C | Column D | Column E |
|-----|----------|----------|----------|----------|----------|
| 18 | **PAYMENT GUIDE** | | | | |
| 19 | | | | | |
| 20 | Asset Value | 36 months | 48 months | 60 months | 72 months |
| 21 | £10,000 | £295 | £227 | £186 | £159 |
| 22 | £25,000 | £737 | £567 | £465 | £397 |
| 23 | £50,000 | £1,475 | £1,134 | £930 | £794 |
| 24 | £75,000 | £2,212 | £1,702 | £1,396 | £1,191 |
| 25 | £100,000 | £2,950 | £2,269 | £1,861 | £1,588 |
| 26 | £150,000 | £4,424 | £3,403 | £2,791 | £2,382 |
| 27 | £200,000 | £5,899 | £4,537 | £3,721 | £3,177 |
| 28 | £250,000 | £7,374 | £5,672 | £4,652 | £3,971 |
| 29 | £500,000 | £14,748 | £11,343 | £9,303 | £7,941 |
| 30 | | | | | |

*Based on 7.5% APR, 10% deposit. Your rate may vary.*

---

## Tab 2: Detailed Calculator

### Extended Input Options

| Row | Column A | Column B | Column C |
|-----|----------|----------|----------|
| 4 | **DETAILED INPUTS** | | |
| 5 | Asset Type | Equipment | (dropdown) |
| 6 | Asset Value (£) | 100000 | |
| 7 | Condition | New | New/Used |
| 8 | | | |
| 9 | **DEPOSIT OPTIONS** | | |
| 10 | Deposit Percentage | 10% | |
| 11 | Deposit Amount | =B6*B10 | |
| 12 | Amount to Finance | =B6-B11 | |
| 13 | | | |
| 14 | **TERM OPTIONS** | | |
| 15 | Finance Term | 60 | months |
| 16 | | | |
| 17 | **RATE ESTIMATE** | | |
| 18 | Credit Profile | Good | Excellent/Good/Fair |
| 19 | Estimated APR | =IF(B18="Excellent",6,IF(B18="Good",7.5,10)) | |
| 20 | | | |
| 21 | **BALLOON PAYMENT** | | |
| 22 | Include Balloon? | No | Yes/No |
| 23 | Balloon % | 20% | |
| 24 | Balloon Amount | =IF(B22="Yes",B12*B23,0) | |

### Results Section

| Row | Column A | Column B | Column C |
|-----|----------|----------|----------|
| 26 | **YOUR PAYMENT ESTIMATE** | | |
| 27 | | | |
| 28 | Monthly Payment | =PMT(B19/100/12,B15,-(B12-B24)) | |
| 29 | Balloon Payment | =B24 | (end of term) |
| 30 | | | |
| 31 | **COST SUMMARY** | | |
| 32 | Deposit Paid | =B11 | |
| 33 | Monthly Payments Total | =B28*B15 | |
| 34 | Balloon Payment | =B24 | |
| 35 | **Grand Total** | =B32+B33+B34 | |
| 36 | Total Interest | =B35-B6 | |

---

## Tab 3: Rate Guide

### Indicative Rate Guide

| Credit Profile | Business Age | Typical APR Range |
|----------------|--------------|-------------------|
| Excellent | 3+ years | 4.9% - 6.5% |
| Good | 2+ years | 6.5% - 8.5% |
| Fair | 1+ year | 8.5% - 12% |
| Limited History | 6+ months | 10% - 15% |

### Factors Affecting Your Rate

**Lower Rates:**
- Strong business financials
- Long trading history
- Good personal credit (directors)
- Higher deposit
- Shorter term
- New equipment from established suppliers

**Higher Rates:**
- Limited trading history
- Previous credit issues
- Lower deposit
- Longer term
- Used equipment
- Specialist/niche equipment

---

## Tab 4: Multiple Asset Calculator

### Finance Multiple Assets at Once

| Row | A | B | C | D | E | F | G |
|-----|---|---|---|---|---|---|---|
| 1 | Asset | Value | Deposit % | Term | Rate | Monthly | Total |
| 2 | Equipment 1 | 50000 | 10% | 60 | 7.5% | =PMT(E2/12,D2,-(B2*(1-C2))) | =F2*D2+B2*C2 |
| 3 | Equipment 2 | 30000 | 10% | 48 | 7.5% | =PMT(E3/12,D3,-(B3*(1-C3))) | =F3*D3+B3*C3 |
| 4 | Equipment 3 | 20000 | 10% | 36 | 8% | =PMT(E4/12,D4,-(B4*(1-C4))) | =F4*D4+B4*C4 |
| 5 | Vehicle 1 | 35000 | 10% | 48 | 7% | =PMT(E5/12,D5,-(B5*(1-C5))) | =F5*D5+B5*C5 |
| 6 | Vehicle 2 | 35000 | 10% | 48 | 7% | =PMT(E6/12,D6,-(B6*(1-C6))) | =F6*D6+B6*C6 |
| 7 | **TOTAL** | =SUM(B2:B6) | | | | =SUM(F2:F6) | =SUM(G2:G6) |

---

## Tab 5: Affordability Check

### Can You Afford It?

| Row | Column A | Column B |
|-----|----------|----------|
| 4 | **YOUR BUSINESS FINANCIALS** | |
| 5 | Monthly Revenue | £50,000 |
| 6 | Monthly Net Profit | £8,000 |
| 7 | Existing Finance Payments | £2,000 |
| 8 | | |
| 9 | **PROPOSED FINANCE** | |
| 10 | New Monthly Payment | £1,500 |
| 11 | | |
| 12 | **AFFORDABILITY METRICS** | |
| 13 | Total Finance Payments | =B7+B10 |
| 14 | Finance as % of Revenue | =B13/B5 |
| 15 | Finance as % of Profit | =B13/B6 |
| 16 | Remaining Profit | =B6-B13 |
| 17 | | |
| 18 | **ASSESSMENT** | |
| 19 | Status | =IF(B14<0.1,"COMFORTABLE",IF(B14<0.15,"MANAGEABLE","REVIEW NEEDED")) |

### Guidelines

| Metric | Green | Amber | Red |
|--------|-------|-------|-----|
| Finance % of Revenue | <10% | 10-15% | >15% |
| Finance % of Profit | <30% | 30-50% | >50% |

---

## Formatting Suggestions

### Visual Design
- Use large, clear fonts for key figures
- Colour-code: Green for positive, Red for caution
- Add the AssetFund logo/branding
- Include clear section dividers

### Input Cells
- Yellow background for user inputs
- Data validation for dropdowns
- Clear labels and help text

### Mobile Friendly
- Keep key calculator on one screen
- Large touch-friendly input areas
- Simple navigation between tabs

---

## Footer Information

### Disclaimer

These calculations are estimates only. Actual payments depend on:
- Your business credit profile
- Asset type and condition  
- Current market rates
- Specific lender criteria

### Get Your Actual Quote

For accurate figures based on your specific circumstances, contact AssetFund.co.uk:

📞 0800 123 4567
📧 hello@assetfund.co.uk
🌐 www.assetfund.co.uk

**Quotes are free, with no obligation and no impact on your credit score.**

---

*Calculator provided by AssetFund.co.uk - Specialist Asset Finance Broker*
*Authorised and regulated by the Financial Conduct Authority*
