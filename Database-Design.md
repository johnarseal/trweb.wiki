Below are the tables


1.tr_peratio_live_daily       # P/E ratio
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | datetime | #time stamp
  + trval | decimal(16,6)

2.tr_price2cf_live_daily      # price to cash flow per share
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | datetime | #time stamp
  + trval | decimal(16,6)

3.tr_ent2ebi_live_daily       # enterprise value to EBITDA
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | datetime | #time stamp
  + trval | decimal(16,6)

4.tr_percentch_live_daily       # price percent change
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | datetime | #time stamp
  + trval | decimal(16,6)

5.tr_priclose_live_daily       # price close
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | datetime | #time stamp
  + trval | decimal(16,6)

6.tr_weektotret_live_daily       # one week total return
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | datetime | #time stamp
  + trval | decimal(16,6)

7.tr_monthtotret_live_daily      # one month total return
  + pk | int | auto increment
  + ric | varchar(16)
  + ts | datetime | #time stamp
  + trval | decimal(16,6)
