This section focuses on how we obtain and process the data before storing it inside the database.

# Data Sources for `financials_annual` and `financials_quarterly`
Currently only sourced from Yahoo Finance API

# Data Sources for `company_owner`
- Form 4 filing (via https://github.com/dgunning/edgartools)

# Data Sources for `company_profile`
- SEC Edgar (via https://github.com/dgunning/edgartools): cik
- Yahoo Finance API: name, address, phone, website
- TradingView: sector, industry

# Data Sources for `company_stock`
- NASDAQ page (https://www.nasdaq.com/market-activity/stocks/{symbol}): name
- Yahoo Finance API: exchange
- Form 4 filing (via https://github.com/dgunning/edgartools): valid_security_titles and invalid_security_titles

# Data Sources for `daily_data`
## Yahoo Finance API
Example usage:
```
import yfinance as yf
ticker = yf.Ticker("AAPL")

# return the current market cap 
ticker.info.get("marketCap", None)

# return a dataframe containing the daily close price and volume starting from last_date. auto_adjust is set to false because we don't want the price to be adjusted by dividend.
ticker.history(start=last_date, auto_adjust=False)[["Close", "Volume"]]
```
If the current market cap is not available from YF API, we will try to obtain it by scraping the YF website, e.g. https://finance.yahoo.com/quote/BBCA.JK/key-statistics?p=AAPL. If the current market cap is still not available, we will manually derive it using the most recently available market cap and close price (assuming the share number is constant). Occasionally we might also have a null market cap for the past date. In that case, we will manually derive it using the current market cap and close price (if available) or resorting to the most recently available market cap and close price.

# Data Sources for `dividend`
Sourced from Yahoo Finance API

# Data Sources for `form_13f_filing`
PLACEHOLDER

# Data Sources for `form_13f_holdings`
PLACEHOLDER

# Data Sources for `form_4_filing`
- Form 4 filing (via https://github.com/dgunning/edgartools)

# Data Sources for `form_4_transaction`
- Form 4 filing (via https://github.com/dgunning/edgartools)
- [sectors_us_cron](https://github.com/supertypeai/sectors_us_cron): price_chg_30d and price_chg_60d

# Data Sources for `institution_profile`
PLACEHOLDER

# Data Sources for `key_stats`
## Yahoo Finance API
Example usage:
```
import yfinance as yf
ticker = yf.Ticker("ADRO.JK")

# return a dictionary
ticker.info

# return a dataframe containing % share held by insiders and institutions
ticker.major_holders
```
The following columns are obtained from `ticker.info`: forward_eps, recommendation_mean, and employee_num. Data from `ticker.major_holders` are processed into a dictionary and stored in `holders_breakdown` column.

# Data Sources for `sec_person`
- Form 4 filing (via https://github.com/dgunning/edgartools)

# Data Sources for `senator_profile`
PLACEHOLDER

# Data Sources for `senator_transaction_disclosure`
PLACEHOLDER











