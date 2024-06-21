This page contains all github repo and actions related to US Sectors.

# [sectors_us_cron](https://github.com/supertypeai/sectors_us_cron)  
Use Github action to perform specific SQL function. `pg_cron` is not available on Neon, so we need this repo as an extrenal scheduler.  
Example usage for `cron_function.py`: 
```
python cron_function.py --name update_price_chg_30d
python cron_function.py --name function_name --args arg1 arg2 arg3
```

# [sectors_us_insider_trading](https://github.com/supertypeai/sectors_us_insider_trading)


# [sectors_us_institution_holding](https://github.com/supertypeai/sectors_us_institution_holding)
PLACHOLDER

# [sectors_yf_data_updater](https://github.com/supertypeai/sectors_yf_data_updater)
Update data from yfinance Python library for the following table:

idx_daily_data
idx_key_stats
idx_financials_quarterly
idx_financials_annual
idx_ipo_perf
Actions:
Name: Update idx_financials_annual with YFDataUpdater

Description: Update annual financial data from YF API. To be used on sectors_etl_pipeline workflow.
Schedule: workflow_dispatch
Name: Update idx_financials_quarterly with YFDataUpdater

Description: Update quarterly financial data from YF API. To be used on sectors_etl_pipeline workflow.
Schedule: workflow_dispatch
Name: Update idx_key_stats with YFDataUpdater

Description: Update idx_key_stats data (forward_eps, recommendation_mean, employee_num) from YF API.
Schedule: cron: '0 13 10 * *' (run at 10th day of every month at 20:00 GMT+7)
**Name: Update idx_ipo_perf

Description: Update null idx_ipo_perf data from YF API.
Schedule: cron: '0 13 10 * *' (run at 10th day of every month at 20:00 GMT+7)

# [sectors_us_profile_updater](https://github.com/supertypeai/sectors_us_profile_updater)  
Add new company information to `company_profile` and `company_stock` tables  
Sample usage: 
```
python company_profile_stock_updater.py AAPL GOOGL AMZN MSFT TSLA
```


