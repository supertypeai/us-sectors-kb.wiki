This page contains all github repo and actions related to US Sectors.

# [sectors_us_cron](https://github.com/supertypeai/sectors_us_cron)  
Use Github action to perform specific SQL function. `pg_cron` is not available on Neon, so we need this repo as an extrenal scheduler.  
Example usage for `cron_function.py`: 
```
python cron_function.py --name update_price_chg_30d
python cron_function.py --name function_name --args arg1 arg2 arg3
```
Actions:  
https://github.com/supertypeai/us-sectors-kb/wiki/Underlying-Structures#database-cron

# [sectors_us_insider_trading](https://github.com/supertypeai/sectors_us_insider_trading)


# [sectors_us_institution_holding](https://github.com/supertypeai/sectors_us_institution_holding)
PLACHOLDER

# [sectors_yf_data_updater](https://github.com/supertypeai/sectors_yf_data_updater)
Update data from yfinance Python library for the following table:
```
daily_data
key_stats
financials_quarterly
financials_annual
```
Actions:
Name: Update US financials_annual with USYFDataUpdater  
Schedule: cron: '0 1 * * 6' # run at 10th day of every saturday at 0:800 GMT+7  
Name: Update idx_financials_quarterly with YFDataUpdater  

Name: Update US financials_quarterly with USYFDataUpdater  
Schedule: cron: '0 1 * * 6' # run at 10th day of every saturday at 0:800 GMT+7  
Name: Update idx_key_stats with YFDataUpdater  

Name: Update US key_stats with USYFDataUpdater  
Schedule cron: '0 13 10 * *' # run at 10th day of every month at 20:00 GMT+7  
Name: Update idx_ipo_perf  

# [sectors_us_profile_updater](https://github.com/supertypeai/sectors_us_profile_updater)  
Add new company information to `company_profile` and `company_stock` tables  
Sample usage: 
```
python company_profile_stock_updater.py AAPL GOOGL AMZN MSFT TSLA
```


