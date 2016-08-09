__Note__: the length of ric for dead firm may exceed 20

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
  + tot_rev | decimal(24,8) | # total revenue
  + sga_exp_tot | decimal(24,8) | # Selling/General/Administrative Expense, Total
  + cost_rev_tot | decimal(24,8) | # Cost of Revenue, Total
  + netinc_after_tax | decimal(24,8) | # Net Income After Taxes
  + tot_com_share_ostd | decimal(24,8) | # Total common Shares Outstanding
  + tot_pref_share_ostd | decimal(24,8) | # Total preferred Shares Outstanding
  + acc_rec_trade | decimal(24,8) | # Accounts Receivable - Trade, Net
  + acc_pay | decimal(24,8) | # Accounts Payable
  + tot_invent | decimal(24,8) | # Total Inventory
  + tot_asset_rep | decimal(24,8) | # Total Assets, Reported
  + tot_cur_asset | decimal(24,8) | # Total Current Assets
  + cash_shortterm_invest | decimal(24,8) | # Cash and Short Term Investments
  + accrued_exp | decimal(24,8) | # Accrued Expenses
  + tot_longterm_debt | decimal(24,8) | # Total Long Term Debt
  + tot_debt | decimal(24,8) | # Total Debt
  + tot_equity | decimal(24,8) | # Total Equity
  + cap_lease | decimal(24,8) | # Current Port. of LT Debt/Capital Leases
  + tot_liability | decimal(24,8) | # Total Liabilities
  + tot_cur_liability | decimal(24,8) | # Total Current Liabilities
  + tot_property | decimal(24,8) | # Property/Plant/Equipment, Total - Net
  + cash_operating | decimal(24,8) | # Cash from Operating Activities
  + cash_finance | decimal(24,8) | # Cash from Financing Activities
  + cash_invest | decimal(24,8) | # Cash from Investing Activities
  + foreign_exch | decimal(24,8) | # Foreign Exchange Effects, Discrete
  + cash_divid_paid | decimal(24,8) | # Total Cash Dividends Paid


