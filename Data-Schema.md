## Data Flow
[[https://github.com/johnarseal/trweb/blob/master/design/dataflow.png]]


## Database & Excel
 The data is directly transitioned from excel to database. So their schema are the same.  
### Daily Price (both live & dead)
 - P/E ratio
 - Price To Cash Flow Per Share
 - Enterprise Value To EBITDA
 - Week -1 Return
 - Monthly Price Close
 - 1 Week Total Return
 - 1 Month Total Return  

### Annual Report (both live & dead)
 - Total Revenue
 - Selling/General/Administrative Expense, Total
 - Cost of Revenue, Total
 - Net Income After Taxes
 - Total Common Shares Outstanding
 - Revenue
 - Accounts Receivable - Trade, Net
 - Accounts Payable
 - Total Inventory
 - Total Assets, Reported
 - Total Current Assets
 - Cash and Short Term Investments
 - Accrued Expenses
 - Total Long Term Debt
 - Total Debt
 - Total Equity
 - Current Port. of LT Debt/Capital Leases
 - Total Current Liabilities
 - Current Ratio
 - Property/Plant/Equipment, Total - Net
 - Cash from Operating Activities
 - Cash from Financing Activities
 - Cash from Investing Activities
 - Foreign Exchange Effects, Discrete
 - Cash Dividends Paid

## Web Presents
### Daily Price (both live & dead)
 - P/E ratio
 - Price To Cash Flow Per Share
 - Enterprise Value To EBITDA
 - Week -1 Return
 - Monthly -2 ~ -4 return (calculated from Monthly Price Close)
 - Monthly -2 ~ -7 return (calculated from Monthly Price Close)
 - Monthly -2 ~ -12 return (calculated from Monthly Price Close)
 - 1 Week Total Return
 - Monthly -2 ~ -4 Total Return (calculated from 1 Month Total Return)
 - Monthly -2 ~ -7 Total Return (calculated from 1 Month Total Return)
 - Monthly -2 ~ -12 Total Return (calculated from 1 Month Total Return)

### Annual Report (both live & dead)
+ __Income Statement__
 - Revenue Growth (cal from Revenue, not total)
 - SG&A  growth (cal from Selling/General/Administrative Expense, Total)
 - Cost of revenue growth (cal from Cost of Revenue, Total)
 - Net Income growth (cal from Net Income After Taxes)
 - Cost of revenue/revenue (not total)
 - SG&A /revenue (not total)
 - Net income /revenue (not total)
 - (Net income-operating cash flows)/(total assets, reported) or (revenue, not total) or (net income after taxes) or (total common shares oustanding)

+ __Balance sheet__
 - Accounts Receivables/revenue (not total)
 - total Inventory/revenue (not total)
 - Total Common Shares Outstanding
 - Revenue
 - Accounts Receivable - Trade, Net
 - Accounts Payable
 - Total Inventory
 - Total Assets, Reported
 - Total Current Assets
 - Cash and Short Term Investments
 - Accrued Expenses
 - Total Long Term Debt
 - Total Debt
 - Total Equity
 - Current Port. of LT Debt/Capital Leases
 - Total Current Liabilities
 - Current Ratio
 - Property/Plant/Equipment, Total - Net
 - Cash from Operating Activities
 - Cash from Financing Activities
 - Cash from Investing Activities
 - Foreign Exchange Effects, Discrete
 - Cash Dividends Paid