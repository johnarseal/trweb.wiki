Below are the tables


1.tr_peratio_daily       # P/E ratio
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | #time stamp
  + trval | decimal(16,6)

2.tr_price2cf_daily      # price to cash flow per share
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | #time stamp
  + trval | decimal(16,6)

3.tr_ent2ebi_daily       # enterprise value to EBITDA
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | #time stamp
  + trval | decimal(16,6)

4.tr_percentch_daily       # price percent change
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | #time stamp
  + trval | decimal(16,6)

5.tr_priclose_daily       # price close
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | #time stamp
  + trval | decimal(16,6)

6.tr_weektotret_daily       # one week total return
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | #time stamp
  + trval | decimal(16,6)

7.tr_monthtotret_daily      # one month total return
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | #time stamp
  + trval | decimal(16,6)

8.tr_report_annual
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | date | # time stamp
  + tot_rev | decimal(16,4) | # total revenue
  + sga_exp_tot | decimal(16,4) | # Selling/General/Administrative Expense, Total
  + cost_rev_tot | decimal(16,4) | # Cost of Revenue, Total
  + netinc_after_tax | decimal(16,4) | # Net Income After Taxes
  + tot_common_share | decimal(16,4) | # Total Common Shares Outstanding
  + revenue | decimal(16,4) 
  + acc_rec_trade | decimal(16,4) | # Accounts Receivable - Trade, Net
  + acc_pay | decimal(16,4) | # Accounts Payable
  + tot_invent | decimal(16,4) | # Total Inventory
  + tot_asset_rep | decimal(16,4) | # Total Assets, Reported
  + tot_cur_asset | decimal(16,4) | # Total Current Assets
  + cash_shortterm_invest | decimal(16,4) | # Cash and Short Term Investments
  + accrued_exp | decimal(16,4) | # Accrued Expenses
  + tot_longterm_debt | decimal(16,4) | # Total Long Term Debt
  + tot_debt | decimal(16,4) | # Total Debt
  + tot_equity | decimal(16,4) | # Total Equity
  + cap_lease | decimal(16,4) | # Current Port. of LT Debt/Capital Leases
  + tot_cur_liability | decimal(16,4) | # Total Current Liabilities
  + cur_ratio | decimal(16,4) | # Current Ratio
  + tot_property | decimal(16,4) | # Property/Plant/Equipment, Total - Net
  + cash_operating | decimal(16,4) | # Cash from Operating Activities
  + cash_finance | decimal(16,4) | # Cash from Financing Activities
  + cash_invest | decimal(16,4) | # Cash from Investing Activities
  + foreign_exch | decimal(16,4) | # Foreign Exchange Effects, Discrete
  + cash_divid_paid | decimal(16,4) | # Cash Dividends Paid


