# Overview
Access the KPIs that is shown in the Börsdata Screener.
The KPI always return the lastest value based on last report and EndDay price.    
There is no history for Screener Kpis.

# Screener API Browser
In the screener at Borsdata you will see an "API URL" button inside the Kpi selection window.  
https://borsdata.se/en/screener  
![ScreenerApiWindow](https://borsdata.blob.core.windows.net/images/api/ScreenerApiWindow.jpg)   
The Url will show you the uniqe Api call for the selected KPI.

# Test API call
Stockprice performance (%) for last 6 month.   
https://apiservice.borsdata.se/v1/instruments/kpis/151/6month/return?authKey=[YOUR_API_KEY]    


## Screener API Browser - "URL is not Found"
Some Kpis in screener will Show "URL is not Found".   
This KPI is shown in the screener but is not a available from Screener API.  
The data is available on the instrument, stockprice or Report data.  

# Return data
You will get a datalist of values. 

| Value | Desc | 
| :---         |     :---    |  
| i   | Instrument Id| 
| n     | Number       | 
| s | string       | 

Some Kpis return numbers and some Kpis return strings.  
There is Kpis that give both.  
Its up to you to select the correct value based on what Kpi you asking for.

Screener KPI call is following  
/v1/instruments/{insid}/kpis/{kpiId}/{calcGroup}/{calc}  


# Kpi Screener List

|	KpiId	|   calcGroup |	Calc	|	Description	|
|  ---          | ----          | -----         | -----                 |  
|	1	|	15year	|	high	|	[Dividend Yield]  high  15year	|
|	1	|	5year	|	high	|	[Dividend Yield]  high  5year	|
|	1	|	7year	|	high	|	[Dividend Yield]  high  7year	|
|	1	|	10year	|	high	|	[Dividend Yield]  high  10year	|
|	1	|	3year	|	high	|	[Dividend Yield]  high  3year	|
|	1	|	1year	|	high	|	[Dividend Yield]  high  1year	|
|	1	|	last	|	latest	|	[Dividend Yield]  latest	|
|	1	|	15year	|	low	|	[Dividend Yield]  low  15year	|
|	1	|	5year	|	low	|	[Dividend Yield]  low  5year	|
|	1	|	7year	|	low	|	[Dividend Yield]  low  7year	|
|	1	|	10year	|	low	|	[Dividend Yield]  low  10year	|
|	1	|	3year	|	low	|	[Dividend Yield]  low  3year	|
|	1	|	1year	|	low	|	[Dividend Yield]  low  1year	|
|	1	|	15year	|	mean	|	[Dividend Yield]  mean  15year	|
|	1	|	5year	|	mean	|	[Dividend Yield]  mean  5year	|
|	1	|	7year	|	mean	|	[Dividend Yield]  mean  7year	|
|	1	|	10year	|	mean	|	[Dividend Yield]  mean  10year	|
|	1	|	3year	|	mean	|	[Dividend Yield]  mean  3year	|
|	1	|	1year	|	mean	|	[Dividend Yield]  mean  1year	|
|	1	|	15year	|	sum	|	[Dividend Yield]  sum  15year	|
|	1	|	5year	|	sum	|	[Dividend Yield]  sum  5year	|
|	1	|	7year	|	sum	|	[Dividend Yield]  sum  7year	|
|	1	|	10year	|	sum	|	[Dividend Yield]  sum  10year	|
|	1	|	3year	|	sum	|	[Dividend Yield]  sum  3year	|
|	1	|	1year	|	sum	|	[Dividend Yield]  sum  1year	|
|	1	|	15year	|	cagr	|	[Dividend Yield]  cagr  15year	|
|	1	|	5year	|	cagr	|	[Dividend Yield]  cagr  5year	|
|	1	|	7year	|	cagr	|	[Dividend Yield]  cagr  7year	|
|	1	|	10year	|	cagr	|	[Dividend Yield]  cagr  10year	|
|	1	|	3year	|	cagr	|	[Dividend Yield]  cagr  3year	|
|	1	|	1year	|	cagr	|	[Dividend Yield]  cagr  1year	|
|	10	|	15year	|	high	|	[EV/EBIT]  high  15year	|
|	10	|	5year	|	high	|	[EV/EBIT]  high  5year	|
|	10	|	7year	|	high	|	[EV/EBIT]  high  7year	|
|	10	|	10year	|	high	|	[EV/EBIT]  high  10year	|
|	10	|	3year	|	high	|	[EV/EBIT]  high  3year	|
|	10	|	1year	|	high	|	[EV/EBIT]  high  1year	|
|	10	|	last	|	latest	|	[EV/EBIT]  latest	|
|	10	|	15year	|	low	|	[EV/EBIT]  low  15year	|
|	10	|	5year	|	low	|	[EV/EBIT]  low  5year	|
|	10	|	7year	|	low	|	[EV/EBIT]  low  7year	|
|	10	|	10year	|	low	|	[EV/EBIT]  low  10year	|
|	10	|	3year	|	low	|	[EV/EBIT]  low  3year	|
|	10	|	1year	|	low	|	[EV/EBIT]  low  1year	|
|	10	|	15year	|	mean	|	[EV/EBIT]  mean  15year	|
|	10	|	5year	|	mean	|	[EV/EBIT]  mean  5year	|
|	10	|	7year	|	mean	|	[EV/EBIT]  mean  7year	|
|	10	|	10year	|	mean	|	[EV/EBIT]  mean  10year	|
|	10	|	3year	|	mean	|	[EV/EBIT]  mean  3year	|
|	10	|	1year	|	mean	|	[EV/EBIT]  mean  1year	|
|	10	|	15year	|	cagr	|	[EV/EBIT]  cagr  15year	|
|	10	|	5year	|	cagr	|	[EV/EBIT]  cagr  5year	|
|	10	|	7year	|	cagr	|	[EV/EBIT]  cagr  7year	|
|	10	|	10year	|	cagr	|	[EV/EBIT]  cagr  10year	|
|	10	|	3year	|	cagr	|	[EV/EBIT]  cagr  3year	|
|	10	|	1year	|	cagr	|	[EV/EBIT]  cagr  1year	|
|	100	|	15year	|	high	|	[Assets growth]  high  15year	|
|	100	|	5year	|	high	|	[Assets growth]  high  5year	|
|	100	|	7year	|	high	|	[Assets growth]  high  7year	|
|	100	|	10year	|	high	|	[Assets growth]  high  10year	|
|	100	|	3year	|	high	|	[Assets growth]  high  3year	|
|	100	|	1year	|	high	|	[Assets growth]  high  1year	|
|	100	|	15year	|	low	|	[Assets growth]  low  15year	|
|	100	|	5year	|	low	|	[Assets growth]  low  5year	|
|	100	|	7year	|	low	|	[Assets growth]  low  7year	|
|	100	|	10year	|	low	|	[Assets growth]  low  10year	|
|	100	|	3year	|	low	|	[Assets growth]  low  3year	|
|	100	|	1year	|	low	|	[Assets growth]  low  1year	|
|	100	|	last	|	latest	|	[Assets growth]  latest	|
|	100	|	15year	|	mean	|	[Assets growth]  mean  15year	|
|	100	|	5year	|	mean	|	[Assets growth]  mean  5year	|
|	100	|	7year	|	mean	|	[Assets growth]  mean  7year	|
|	100	|	10year	|	mean	|	[Assets growth]  mean  10year	|
|	100	|	3year	|	mean	|	[Assets growth]  mean  3year	|
|	100	|	1year	|	mean	|	[Assets growth]  mean  1year	|
|	100	|	15year	|	cagr	|	[Assets growth]  cagr  15year	|
|	100	|	5year	|	cagr	|	[Assets growth]  cagr  5year	|
|	100	|	7year	|	cagr	|	[Assets growth]  cagr  7year	|
|	100	|	10year	|	cagr	|	[Assets growth]  cagr  10year	|
|	100	|	3year	|	cagr	|	[Assets growth]  cagr  3year	|
|	100	|	1year	|	cagr	|	[Assets growth]  cagr  1year	|
|	11	|	15year	|	high	|	[EV/EBITDA]  high  15year	|
|	11	|	5year	|	high	|	[EV/EBITDA]  high  5year	|
|	11	|	7year	|	high	|	[EV/EBITDA]  high  7year	|
|	11	|	10year	|	high	|	[EV/EBITDA]  high  10year	|
|	11	|	3year	|	high	|	[EV/EBITDA]  high  3year	|
|	11	|	1year	|	high	|	[EV/EBITDA]  high  1year	|
|	11	|	last	|	latest	|	[EV/EBITDA]  latest	|
|	11	|	15year	|	low	|	[EV/EBITDA]  low  15year	|
|	11	|	5year	|	low	|	[EV/EBITDA]  low  5year	|
|	11	|	7year	|	low	|	[EV/EBITDA]  low  7year	|
|	11	|	10year	|	low	|	[EV/EBITDA]  low  10year	|
|	11	|	3year	|	low	|	[EV/EBITDA]  low  3year	|
|	11	|	1year	|	low	|	[EV/EBITDA]  low  1year	|
|	11	|	15year	|	mean	|	[EV/EBITDA]  mean  15year	|
|	11	|	5year	|	mean	|	[EV/EBITDA]  mean  5year	|
|	11	|	7year	|	mean	|	[EV/EBITDA]  mean  7year	|
|	11	|	10year	|	mean	|	[EV/EBITDA]  mean  10year	|
|	11	|	3year	|	mean	|	[EV/EBITDA]  mean  3year	|
|	11	|	1year	|	mean	|	[EV/EBITDA]  mean  1year	|
|	11	|	15year	|	cagr	|	[EV/EBITDA]  cagr  15year	|
|	11	|	5year	|	cagr	|	[EV/EBITDA]  cagr  5year	|
|	11	|	7year	|	cagr	|	[EV/EBITDA]  cagr  7year	|
|	11	|	10year	|	cagr	|	[EV/EBITDA]  cagr  10year	|
|	11	|	3year	|	cagr	|	[EV/EBITDA]  cagr  3year	|
|	11	|	1year	|	cagr	|	[EV/EBITDA]  cagr  1year	|
|	12	|	15year	|	high	|	[EV/E]  high  15year	|
|	12	|	5year	|	high	|	[EV/E]  high  5year	|
|	12	|	7year	|	high	|	[EV/E]  high  7year	|
|	12	|	10year	|	high	|	[EV/E]  high  10year	|
|	12	|	3year	|	high	|	[EV/E]  high  3year	|
|	12	|	1year	|	high	|	[EV/E]  high  1year	|
|	12	|	last	|	latest	|	[EV/E]  latest	|
|	12	|	15year	|	low	|	[EV/E]  low  15year	|
|	12	|	5year	|	low	|	[EV/E]  low  5year	|
|	12	|	7year	|	low	|	[EV/E]  low  7year	|
|	12	|	10year	|	low	|	[EV/E]  low  10year	|
|	12	|	3year	|	low	|	[EV/E]  low  3year	|
|	12	|	1year	|	low	|	[EV/E]  low  1year	|
|	12	|	15year	|	mean	|	[EV/E]  mean  15year	|
|	12	|	5year	|	mean	|	[EV/E]  mean  5year	|
|	12	|	7year	|	mean	|	[EV/E]  mean  7year	|
|	12	|	10year	|	mean	|	[EV/E]  mean  10year	|
|	12	|	3year	|	mean	|	[EV/E]  mean  3year	|
|	12	|	1year	|	mean	|	[EV/E]  mean  1year	|
|	12	|	15year	|	cagr	|	[EV/E]  cagr  15year	|
|	12	|	5year	|	cagr	|	[EV/E]  cagr  5year	|
|	12	|	7year	|	cagr	|	[EV/E]  cagr  7year	|
|	12	|	10year	|	cagr	|	[EV/E]  cagr  10year	|
|	12	|	3year	|	cagr	|	[EV/E]  cagr  3year	|
|	12	|	1year	|	cagr	|	[EV/E]  cagr  1year	|
|	125	|	15year	|	high	|	[Profit  before tax]  high  15year	|
|	125	|	5year	|	high	|	[Profit  before tax]  high  5year	|
|	125	|	7year	|	high	|	[Profit  before tax]  high  7year	|
|	125	|	10year	|	high	|	[Profit  before tax]  high  10year	|
|	125	|	3year	|	high	|	[Profit  before tax]  high  3year	|
|	125	|	1year	|	high	|	[Profit  before tax]  high  1year	|
|	125	|	15year	|	low	|	[Profit  before tax]  low  15year	|
|	125	|	5year	|	low	|	[Profit  before tax]  low  5year	|
|	125	|	7year	|	low	|	[Profit  before tax]  low  7year	|
|	125	|	10year	|	low	|	[Profit  before tax]  low  10year	|
|	125	|	3year	|	low	|	[Profit  before tax]  low  3year	|
|	125	|	1year	|	low	|	[Profit  before tax]  low  1year	|
|	125	|	last	|	latest	|	[Profit  before tax] latest	|
|	125	|	15year	|	mean	|	[Profit  before tax]  mean  15year	|
|	125	|	5year	|	mean	|	[Profit  before tax]  mean  5year	|
|	125	|	7year	|	mean	|	[Profit  before tax]  mean  7year	|
|	125	|	10year	|	mean	|	[Profit  before tax]  mean  10year	|
|	125	|	3year	|	mean	|	[Profit  before tax]  mean  3year	|
|	125	|	1year	|	mean	|	[Profit  before tax]  mean  1year	|
|	125	|	15year	|	sum	|	[Profit  before tax]  sum  15year	|
|	125	|	5year	|	sum	|	[Profit  before tax]  sum  5year	|
|	125	|	7year	|	sum	|	[Profit  before tax]  sum  7year	|
|	125	|	10year	|	sum	|	[Profit  before tax]  sum  10year	|
|	125	|	3year	|	sum	|	[Profit  before tax]  sum  3year	|
|	125	|	1year	|	sum	|	[Profit  before tax]  sum  1year	|
|	125	|	15year	|	cagr	|	[Profit  before tax]  cagr  15year	|
|	125	|	5year	|	cagr	|	[Profit  before tax]  cagr  5year	|
|	125	|	7year	|	cagr	|	[Profit  before tax]  cagr  7year	|
|	125	|	10year	|	cagr	|	[Profit  before tax]  cagr  10year	|
|	125	|	3year	|	cagr	|	[Profit  before tax]  cagr  3year	|
|	125	|	1year	|	cagr	|	[Profit  before tax]  cagr  1year	|
|	125	|	last	|	psh	|	[Profit  before tax]  psh	|
|	126	|	15year	|	high	|	[Intangible assets]  high  15year	|
|	126	|	5year	|	high	|	[Intangible assets]  high  5year	|
|	126	|	7year	|	high	|	[Intangible assets]  high  7year	|
|	126	|	10year	|	high	|	[Intangible assets]  high  10year	|
|	126	|	3year	|	high	|	[Intangible assets]  high  3year	|
|	126	|	1year	|	high	|	[Intangible assets]  high  1year	|
|	126	|	15year	|	low	|	[Intangible assets]  low  15year	|
|	126	|	5year	|	low	|	[Intangible assets]  low  5year	|
|	126	|	7year	|	low	|	[Intangible assets]  low  7year	|
|	126	|	10year	|	low	|	[Intangible assets]  low  10year	|
|	126	|	3year	|	low	|	[Intangible assets]  low  3year	|
|	126	|	1year	|	low	|	[Intangible assets]  low  1year	|
|	126	|	last	|	latest	|	[Intangible assets] latest	|
|	126	|	15year	|	mean	|	[Intangible assets]  mean  15year	|
|	126	|	5year	|	mean	|	[Intangible assets]  mean  5year	|
|	126	|	7year	|	mean	|	[Intangible assets]  mean  7year	|
|	126	|	10year	|	mean	|	[Intangible assets]  mean  10year	|
|	126	|	3year	|	mean	|	[Intangible assets]  mean  3year	|
|	126	|	1year	|	mean	|	[Intangible assets]  mean  1year	|
|	126	|	15year	|	sum	|	[Intangible assets]  sum  15year	|
|	126	|	5year	|	sum	|	[Intangible assets]  sum  5year	|
|	126	|	7year	|	sum	|	[Intangible assets]  sum  7year	|
|	126	|	10year	|	sum	|	[Intangible assets]  sum  10year	|
|	126	|	3year	|	sum	|	[Intangible assets]  sum  3year	|
|	126	|	1year	|	sum	|	[Intangible assets]  sum  1year	|
|	126	|	15year	|	cagr	|	[Intangible assets]  cagr  15year	|
|	126	|	5year	|	cagr	|	[Intangible assets]  cagr  5year	|
|	126	|	7year	|	cagr	|	[Intangible assets]  cagr  7year	|
|	126	|	10year	|	cagr	|	[Intangible assets]  cagr  10year	|
|	126	|	3year	|	cagr	|	[Intangible assets]  cagr  3year	|
|	126	|	1year	|	cagr	|	[Intangible assets]  cagr  1year	|
|	126	|	last	|	psh	|	[Intangible assets]  psh	|
|	127	|	15year	|	high	|	[Tangible assets]  high  15year	|
|	127	|	5year	|	high	|	[Tangible assets]  high  5year	|
|	127	|	7year	|	high	|	[Tangible assets]  high  7year	|
|	127	|	10year	|	high	|	[Tangible assets]  high  10year	|
|	127	|	3year	|	high	|	[Tangible assets]  high  3year	|
|	127	|	1year	|	high	|	[Tangible assets]  high  1year	|
|	127	|	15year	|	low	|	[Tangible assets]  low  15year	|
|	127	|	5year	|	low	|	[Tangible assets]  low  5year	|
|	127	|	7year	|	low	|	[Tangible assets]  low  7year	|
|	127	|	10year	|	low	|	[Tangible assets]  low  10year	|
|	127	|	3year	|	low	|	[Tangible assets]  low  3year	|
|	127	|	1year	|	low	|	[Tangible assets]  low  1year	|
|	127	|	last	|	latest	|	[Tangible assets]  latest	|
|	127	|	15year	|	mean	|	[Tangible assets]  mean  15year	|
|	127	|	5year	|	mean	|	[Tangible assets]  mean  5year	|
|	127	|	7year	|	mean	|	[Tangible assets]  mean  7year	|
|	127	|	10year	|	mean	|	[Tangible assets]  mean  10year	|
|	127	|	3year	|	mean	|	[Tangible assets]  mean  3year	|
|	127	|	1year	|	mean	|	[Tangible assets]  mean  1year	|
|	127	|	15year	|	sum	|	[Tangible assets]  sum  15year	|
|	127	|	5year	|	sum	|	[Tangible assets]  sum  5year	|
|	127	|	7year	|	sum	|	[Tangible assets]  sum  7year	|
|	127	|	10year	|	sum	|	[Tangible assets]  sum  10year	|
|	127	|	3year	|	sum	|	[Tangible assets]  sum  3year	|
|	127	|	1year	|	sum	|	[Tangible assets]  sum  1year	|
|	127	|	15year	|	cagr	|	[Tangible assets]  cagr  15year	|
|	127	|	5year	|	cagr	|	[Tangible assets]  cagr  5year	|
|	127	|	7year	|	cagr	|	[Tangible assets]  cagr  7year	|
|	127	|	10year	|	cagr	|	[Tangible assets]  cagr  10year	|
|	127	|	3year	|	cagr	|	[Tangible assets]  cagr  3year	|
|	127	|	1year	|	cagr	|	[Tangible assets]  cagr  1year	|
|	127	|	last	|	psh	|	[Tangible assets]  psh	|
|	129	|	15year	|	high	|	[Non-current assets]  high  15year	|
|	129	|	5year	|	high	|	[Non-current assets]  high  5year	|
|	129	|	7year	|	high	|	[Non-current assets]  high  7year	|
|	129	|	10year	|	high	|	[Non-current assets]  high  10year	|
|	129	|	3year	|	high	|	[Non-current assets]  high  3year	|
|	129	|	1year	|	high	|	[Non-current assets]  high  1year	|
|	129	|	15year	|	low	|	[Non-current assets]  low  15year	|
|	129	|	5year	|	low	|	[Non-current assets]  low  5year	|
|	129	|	7year	|	low	|	[Non-current assets]  low  7year	|
|	129	|	10year	|	low	|	[Non-current assets]  low  10year	|
|	129	|	3year	|	low	|	[Non-current assets]  low  3year	|
|	129	|	1year	|	low	|	[Non-current assets]  low  1year	|
|	129	|	last	|	latest	|	[Non-current assets]  latest	|
|	129	|	15year	|	mean	|	[Non-current assets]  mean  15year	|
|	129	|	5year	|	mean	|	[Non-current assets]  mean  5year	|
|	129	|	7year	|	mean	|	[Non-current assets]  mean  7year	|
|	129	|	10year	|	mean	|	[Non-current assets]  mean  10year	|
|	129	|	3year	|	mean	|	[Non-current assets]  mean  3year	|
|	129	|	1year	|	mean	|	[Non-current assets]  mean  1year	|
|	129	|	15year	|	sum	|	[Non-current assets]  sum  15year	|
|	129	|	5year	|	sum	|	[Non-current assets]  sum  5year	|
|	129	|	7year	|	sum	|	[Non-current assets]  sum  7year	|
|	129	|	10year	|	sum	|	[Non-current assets]  sum  10year	|
|	129	|	3year	|	sum	|	[Non-current assets]  sum  3year	|
|	129	|	1year	|	sum	|	[Non-current assets]  sum  1year	|
|	129	|	15year	|	cagr	|	[Non-current assets]  cagr  15year	|
|	129	|	5year	|	cagr	|	[Non-current assets]  cagr  5year	|
|	129	|	7year	|	cagr	|	[Non-current assets]  cagr  7year	|
|	129	|	10year	|	cagr	|	[Non-current assets]  cagr  10year	|
|	129	|	3year	|	cagr	|	[Non-current assets]  cagr  3year	|
|	129	|	1year	|	cagr	|	[Non-current assets]  cagr  1year	|
|	129	|	last	|	psh	|	[Non-current assets]  psh	|
|	13	|	15year	|	high	|	[EV/FCF]  high  15year	|
|	13	|	5year	|	high	|	[EV/FCF]  high  5year	|
|	13	|	7year	|	high	|	[EV/FCF]  high  7year	|
|	13	|	10year	|	high	|	[EV/FCF]  high  10year	|
|	13	|	3year	|	high	|	[EV/FCF]  high  3year	|
|	13	|	1year	|	high	|	[EV/FCF]  high  1year	|
|	13	|	last	|	latest	|	[EV/FCF]  latest	|
|	13	|	15year	|	low	|	[EV/FCF]  low  15year	|
|	13	|	5year	|	low	|	[EV/FCF]  low  5year	|
|	13	|	7year	|	low	|	[EV/FCF]  low  7year	|
|	13	|	10year	|	low	|	[EV/FCF]  low  10year	|
|	13	|	3year	|	low	|	[EV/FCF]  low  3year	|
|	13	|	1year	|	low	|	[EV/FCF]  low  1year	|
|	13	|	15year	|	mean	|	[EV/FCF]  mean  15year	|
|	13	|	5year	|	mean	|	[EV/FCF]  mean  5year	|
|	13	|	7year	|	mean	|	[EV/FCF]  mean  7year	|
|	13	|	10year	|	mean	|	[EV/FCF]  mean  10year	|
|	13	|	3year	|	mean	|	[EV/FCF]  mean  3year	|
|	13	|	1year	|	mean	|	[EV/FCF]  mean  1year	|
|	13	|	15year	|	cagr	|	[EV/FCF]  cagr  15year	|
|	13	|	5year	|	cagr	|	[EV/FCF]  cagr  5year	|
|	13	|	7year	|	cagr	|	[EV/FCF]  cagr  7year	|
|	13	|	10year	|	cagr	|	[EV/FCF]  cagr  10year	|
|	13	|	3year	|	cagr	|	[EV/FCF]  cagr  3year	|
|	13	|	1year	|	cagr	|	[EV/FCF]  cagr  1year	|
|	130	|	15year	|	high	|	[Cash]  high  15year	|
|	130	|	5year	|	high	|	[Cash]  high  5year	|
|	130	|	7year	|	high	|	[Cash]  high  7year	|
|	130	|	10year	|	high	|	[Cash]  high  10year	|
|	130	|	3year	|	high	|	[Cash]  high  3year	|
|	130	|	1year	|	high	|	[Cash]  high  1year	|
|	130	|	15year	|	low	|	[Cash]  low  15year	|
|	130	|	5year	|	low	|	[Cash]  low  5year	|
|	130	|	7year	|	low	|	[Cash]  low  7year	|
|	130	|	10year	|	low	|	[Cash]  low  10year	|
|	130	|	3year	|	low	|	[Cash]  low  3year	|
|	130	|	1year	|	low	|	[Cash]  low  1year	|
|	130	|	last	|	latest	|	[Cash]  latest	|
|	130	|	15year	|	mean	|	[Cash]  mean  15year	|
|	130	|	5year	|	mean	|	[Cash]  mean  5year	|
|	130	|	7year	|	mean	|	[Cash]  mean  7year	|
|	130	|	10year	|	mean	|	[Cash]  mean  10year	|
|	130	|	3year	|	mean	|	[Cash]  mean  3year	|
|	130	|	1year	|	mean	|	[Cash]  mean  1year	|
|	130	|	15year	|	sum	|	[Cash]  sum  15year	|
|	130	|	5year	|	sum	|	[Cash]  sum  5year	|
|	130	|	7year	|	sum	|	[Cash]  sum  7year	|
|	130	|	10year	|	sum	|	[Cash]  sum  10year	|
|	130	|	3year	|	sum	|	[Cash]  sum  3year	|
|	130	|	1year	|	sum	|	[Cash]  sum  1year	|
|	130	|	15year	|	cagr	|	[Cash]  cagr  15year	|
|	130	|	5year	|	cagr	|	[Cash]  cagr  5year	|
|	130	|	7year	|	cagr	|	[Cash]  cagr  7year	|
|	130	|	10year	|	cagr	|	[Cash]  cagr  10year	|
|	130	|	3year	|	cagr	|	[Cash]  cagr  3year	|
|	130	|	1year	|	cagr	|	[Cash]  cagr  1year	|
|	130	|	last	|	psh	|	[Cash]  psh	|
|	131	|	15year	|	high	|	[Current assets]  high  15year	|
|	131	|	5year	|	high	|	[Current assets]  high  5year	|
|	131	|	7year	|	high	|	[Current assets]  high  7year	|
|	131	|	10year	|	high	|	[Current assets]  high  10year	|
|	131	|	3year	|	high	|	[Current assets]  high  3year	|
|	131	|	1year	|	high	|	[Current assets]  high  1year	|
|	131	|	15year	|	low	|	[Current assets]  low  15year	|
|	131	|	5year	|	low	|	[Current assets]  low  5year	|
|	131	|	7year	|	low	|	[Current assets]  low  7year	|
|	131	|	10year	|	low	|	[Current assets]  low  10year	|
|	131	|	3year	|	low	|	[Current assets]  low  3year	|
|	131	|	1year	|	low	|	[Current assets]  low  1year	|
|	131	|	last	|	latest	|	[Current assets]  latest	|
|	131	|	15year	|	mean	|	[Current assets]  mean  15year	|
|	131	|	5year	|	mean	|	[Current assets]  mean  5year	|
|	131	|	7year	|	mean	|	[Current assets]  mean  7year	|
|	131	|	10year	|	mean	|	[Current assets]  mean  10year	|
|	131	|	3year	|	mean	|	[Current assets]  mean  3year	|
|	131	|	1year	|	mean	|	[Current assets]  mean  1year	|
|	131	|	15year	|	sum	|	[Current assets]  sum  15year	|
|	131	|	5year	|	sum	|	[Current assets]  sum  5year	|
|	131	|	7year	|	sum	|	[Current assets]  sum  7year	|
|	131	|	10year	|	sum	|	[Current assets]  sum  10year	|
|	131	|	3year	|	sum	|	[Current assets]  sum  3year	|
|	131	|	1year	|	sum	|	[Current assets]  sum  1year	|
|	131	|	15year	|	cagr	|	[Current assets]  cagr  15year	|
|	131	|	5year	|	cagr	|	[Current assets]  cagr  5year	|
|	131	|	7year	|	cagr	|	[Current assets]  cagr  7year	|
|	131	|	10year	|	cagr	|	[Current assets]  cagr  10year	|
|	131	|	3year	|	cagr	|	[Current assets]  cagr  3year	|
|	131	|	1year	|	cagr	|	[Current assets]  cagr  1year	|
|	131	|	last	|	psh	|	[Current assets]  psh	|
|	132	|	15year	|	high	|	[Non-current liabilities]  high  15year	|
|	132	|	5year	|	high	|	[Non-current liabilities]  high  5year	|
|	132	|	7year	|	high	|	[Non-current liabilities]  high  7year	|
|	132	|	10year	|	high	|	[Non-current liabilities]  high  10year	|
|	132	|	3year	|	high	|	[Non-current liabilities]  high  3year	|
|	132	|	1year	|	high	|	[Non-current liabilities]  high  1year	|
|	132	|	15year	|	low	|	[Non-current liabilities]  low  15year	|
|	132	|	5year	|	low	|	[Non-current liabilities]  low  5year	|
|	132	|	7year	|	low	|	[Non-current liabilities]  low  7year	|
|	132	|	10year	|	low	|	[Non-current liabilities]  low  10year	|
|	132	|	3year	|	low	|	[Non-current liabilities]  low  3year	|
|	132	|	1year	|	low	|	[Non-current liabilities]  low  1year	|
|	132	|	last	|	latest	|	[Non-current liabilities]  latest	|
|	132	|	15year	|	mean	|	[Non-current liabilities]  mean  15year	|
|	132	|	5year	|	mean	|	[Non-current liabilities]  mean  5year	|
|	132	|	7year	|	mean	|	[Non-current liabilities]  mean  7year	|
|	132	|	10year	|	mean	|	[Non-current liabilities]  mean  10year	|
|	132	|	3year	|	mean	|	[Non-current liabilities]  mean  3year	|
|	132	|	1year	|	mean	|	[Non-current liabilities]  mean  1year	|
|	132	|	15year	|	sum	|	[Non-current liabilities]  sum  15year	|
|	132	|	5year	|	sum	|	[Non-current liabilities]  sum  5year	|
|	132	|	7year	|	sum	|	[Non-current liabilities]  sum  7year	|
|	132	|	10year	|	sum	|	[Non-current liabilities]  sum  10year	|
|	132	|	3year	|	sum	|	[Non-current liabilities]  sum  3year	|
|	132	|	1year	|	sum	|	[Non-current liabilities]  sum  1year	|
|	132	|	15year	|	cagr	|	[Non-current liabilities]  cagr  15year	|
|	132	|	5year	|	cagr	|	[Non-current liabilities]  cagr  5year	|
|	132	|	7year	|	cagr	|	[Non-current liabilities]  cagr  7year	|
|	132	|	10year	|	cagr	|	[Non-current liabilities]  cagr  10year	|
|	132	|	3year	|	cagr	|	[Non-current liabilities]  cagr  3year	|
|	132	|	1year	|	cagr	|	[Non-current liabilities]  cagr  1year	|
|	132	|	last	|	psh	|	[Non-current liabilities]  psh	|
|	133	|	15year	|	high	|	[Current liabilities]  high  15year	|
|	133	|	5year	|	high	|	[Current liabilities]  high  5year	|
|	133	|	7year	|	high	|	[Current liabilities]  high  7year	|
|	133	|	10year	|	high	|	[Current liabilities]  high  10year	|
|	133	|	3year	|	high	|	[Current liabilities]  high  3year	|
|	133	|	1year	|	high	|	[Current liabilities]  high  1year	|
|	133	|	15year	|	low	|	[Current liabilities]  low  15year	|
|	133	|	5year	|	low	|	[Current liabilities]  low  5year	|
|	133	|	7year	|	low	|	[Current liabilities]  low  7year	|
|	133	|	10year	|	low	|	[Current liabilities]  low  10year	|
|	133	|	3year	|	low	|	[Current liabilities]  low  3year	|
|	133	|	1year	|	low	|	[Current liabilities]  low  1year	|
|	133	|	last	|	latest	|	[Current liabilities]  latest	|
|	133	|	15year	|	mean	|	[Current liabilities]  mean  15year	|
|	133	|	5year	|	mean	|	[Current liabilities]  mean  5year	|
|	133	|	7year	|	mean	|	[Current liabilities]  mean  7year	|
|	133	|	10year	|	mean	|	[Current liabilities]  mean  10year	|
|	133	|	3year	|	mean	|	[Current liabilities]  mean  3year	|
|	133	|	1year	|	mean	|	[Current liabilities]  mean  1year	|
|	133	|	15year	|	sum	|	[Current liabilities]  sum  15year	|
|	133	|	5year	|	sum	|	[Current liabilities]  sum  5year	|
|	133	|	7year	|	sum	|	[Current liabilities]  sum  7year	|
|	133	|	10year	|	sum	|	[Current liabilities]  sum  10year	|
|	133	|	3year	|	sum	|	[Current liabilities]  sum  3year	|
|	133	|	1year	|	sum	|	[Current liabilities]  sum  1year	|
|	133	|	15year	|	cagr	|	[Current liabilities]  cagr  15year	|
|	133	|	5year	|	cagr	|	[Current liabilities]  cagr  5year	|
|	133	|	7year	|	cagr	|	[Current liabilities]  cagr  7year	|
|	133	|	10year	|	cagr	|	[Current liabilities]  cagr  10year	|
|	133	|	3year	|	cagr	|	[Current liabilities]  cagr  3year	|
|	133	|	1year	|	cagr	|	[Current liabilities]  cagr  1year	|
|	133	|	last	|	psh	|	[Current liabilities]  psh	|
|	134	|	15year	|	high	|	[Total Equity and Liabilities]  high  15year	|
|	134	|	5year	|	high	|	[Total Equity and Liabilities]  high  5year	|
|	134	|	7year	|	high	|	[Total Equity and Liabilities]  high  7year	|
|	134	|	10year	|	high	|	[Total Equity and Liabilities]  high  10year	|
|	134	|	3year	|	high	|	[Total Equity and Liabilities]  high  3year	|
|	134	|	1year	|	high	|	[Total Equity and Liabilities]  high  1year	|
|	134	|	15year	|	low	|	[Total Equity and Liabilities]  low  15year	|
|	134	|	5year	|	low	|	[Total Equity and Liabilities]  low  5year	|
|	134	|	7year	|	low	|	[Total Equity and Liabilities]  low  7year	|
|	134	|	10year	|	low	|	[Total Equity and Liabilities]  low  10year	|
|	134	|	3year	|	low	|	[Total Equity and Liabilities]  low  3year	|
|	134	|	1year	|	low	|	[Total Equity and Liabilities]  low  1year	|
|	134	|	last	|	latest	|	[Total Equity and Liabilities]  latest	|
|	134	|	15year	|	mean	|	[Total Equity and Liabilities]  mean  15year	|
|	134	|	5year	|	mean	|	[Total Equity and Liabilities]  mean  5year	|
|	134	|	7year	|	mean	|	[Total Equity and Liabilities]  mean  7year	|
|	134	|	10year	|	mean	|	[Total Equity and Liabilities]  mean  10year	|
|	134	|	3year	|	mean	|	[Total Equity and Liabilities]  mean  3year	|
|	134	|	1year	|	mean	|	[Total Equity and Liabilities]  mean  1year	|
|	134	|	15year	|	sum	|	[Total Equity and Liabilities]  sum  15year	|
|	134	|	5year	|	sum	|	[Total Equity and Liabilities]  sum  5year	|
|	134	|	7year	|	sum	|	[Total Equity and Liabilities]  sum  7year	|
|	134	|	10year	|	sum	|	[Total Equity and Liabilities]  sum  10year	|
|	134	|	3year	|	sum	|	[Total Equity and Liabilities]  sum  3year	|
|	134	|	1year	|	sum	|	[Total Equity and Liabilities]  sum  1year	|
|	134	|	15year	|	cagr	|	[Total Equity and Liabilities]  cagr  15year	|
|	134	|	5year	|	cagr	|	[Total Equity and Liabilities]  cagr  5year	|
|	134	|	7year	|	cagr	|	[Total Equity and Liabilities]  cagr  7year	|
|	134	|	10year	|	cagr	|	[Total Equity and Liabilities]  cagr  10year	|
|	134	|	3year	|	cagr	|	[Total Equity and Liabilities]  cagr  3year	|
|	134	|	1year	|	cagr	|	[Total Equity and Liabilities]  cagr  1year	|
|	134	|	last	|	psh	|	[Total Equity and Liabilities]  psh	|
|	135	|	15year	|	high	|	[Gross profit]  high  15year	|
|	135	|	5year	|	high	|	[Gross profit]  high  5year	|
|	135	|	7year	|	high	|	[Gross profit]  high  7year	|
|	135	|	10year	|	high	|	[Gross profit]  high  10year	|
|	135	|	3year	|	high	|	[Gross profit]  high  3year	|
|	135	|	1year	|	high	|	[Gross profit]  high  1year	|
|	135	|	15year	|	low	|	[Gross profit]  low  15year	|
|	135	|	5year	|	low	|	[Gross profit]  low  5year	|
|	135	|	7year	|	low	|	[Gross profit]  low  7year	|
|	135	|	10year	|	low	|	[Gross profit]  low  10year	|
|	135	|	3year	|	low	|	[Gross profit]  low  3year	|
|	135	|	1year	|	low	|	[Gross profit]  low  1year	|
|	135	|	last	|	latest	|	[Gross profit]  latest	|
|	135	|	15year	|	mean	|	[Gross profit]  mean  15year	|
|	135	|	5year	|	mean	|	[Gross profit]  mean  5year	|
|	135	|	7year	|	mean	|	[Gross profit]  mean  7year	|
|	135	|	10year	|	mean	|	[Gross profit]  mean  10year	|
|	135	|	3year	|	mean	|	[Gross profit]  mean  3year	|
|	135	|	1year	|	mean	|	[Gross profit]  mean  1year	|
|	135	|	15year	|	sum	|	[Gross profit]  sum  15year	|
|	135	|	5year	|	sum	|	[Gross profit]  sum  5year	|
|	135	|	7year	|	sum	|	[Gross profit]  sum  7year	|
|	135	|	10year	|	sum	|	[Gross profit]  sum  10year	|
|	135	|	3year	|	sum	|	[Gross profit]  sum  3year	|
|	135	|	1year	|	sum	|	[Gross profit]  sum  1year	|
|	135	|	15year	|	cagr	|	[Gross profit]  cagr  15year	|
|	135	|	5year	|	cagr	|	[Gross profit]  cagr  5year	|
|	135	|	7year	|	cagr	|	[Gross profit]  cagr  7year	|
|	135	|	10year	|	cagr	|	[Gross profit]  cagr  10year	|
|	135	|	3year	|	cagr	|	[Gross profit]  cagr  3year	|
|	135	|	1year	|	cagr	|	[Gross profit]  cagr  1year	|
|	135	|	last	|	psh	|	[Gross profit]  psh	|
|	137	|	15year	|	high	|	[Total liabilities]  high  15year	|
|	137	|	5year	|	high	|	[Total liabilities]  high  5year	|
|	137	|	7year	|	high	|	[Total liabilities]  high  7year	|
|	137	|	10year	|	high	|	[Total liabilities]  high  10year	|
|	137	|	3year	|	high	|	[Total liabilities]  high  3year	|
|	137	|	1year	|	high	|	[Total liabilities]  high  1year	|
|	137	|	15year	|	low	|	[Total liabilities]  low  15year	|
|	137	|	5year	|	low	|	[Total liabilities]  low  5year	|
|	137	|	7year	|	low	|	[Total liabilities]  low  7year	|
|	137	|	10year	|	low	|	[Total liabilities]  low  10year	|
|	137	|	3year	|	low	|	[Total liabilities]  low  3year	|
|	137	|	1year	|	low	|	[Total liabilities]  low  1year	|
|	137	|	last	|	latest	|	[Total liabilities]  latest	|
|	137	|	15year	|	mean	|	[Total liabilities]  mean  15year	|
|	137	|	5year	|	mean	|	[Total liabilities]  mean  5year	|
|	137	|	7year	|	mean	|	[Total liabilities]  mean  7year	|
|	137	|	10year	|	mean	|	[Total liabilities]  mean  10year	|
|	137	|	3year	|	mean	|	[Total liabilities]  mean  3year	|
|	137	|	1year	|	mean	|	[Total liabilities]  mean  1year	|
|	137	|	15year	|	sum	|	[Total liabilities]  sum  15year	|
|	137	|	5year	|	sum	|	[Total liabilities]  sum  5year	|
|	137	|	7year	|	sum	|	[Total liabilities]  sum  7year	|
|	137	|	10year	|	sum	|	[Total liabilities]  sum  10year	|
|	137	|	3year	|	sum	|	[Total liabilities]  sum  3year	|
|	137	|	1year	|	sum	|	[Total liabilities]  sum  1year	|
|	137	|	15year	|	cagr	|	[Total liabilities]  cagr  15year	|
|	137	|	5year	|	cagr	|	[Total liabilities]  cagr  5year	|
|	137	|	7year	|	cagr	|	[Total liabilities]  cagr  7year	|
|	137	|	10year	|	cagr	|	[Total liabilities]  cagr  10year	|
|	137	|	3year	|	cagr	|	[Total liabilities]  cagr  3year	|
|	137	|	1year	|	cagr	|	[Total liabilities]  cagr  1year	|
|	137	|	last	|	psh	|	[Total liabilities]  psh	|
|	138	|	15year	|	high	|	[Cash flow - Financing ]  high  15year	|
|	138	|	5year	|	high	|	[Cash flow - Financing ]  high  5year	|
|	138	|	7year	|	high	|	[Cash flow - Financing ]  high  7year	|
|	138	|	10year	|	high	|	[Cash flow - Financing ]  high  10year	|
|	138	|	3year	|	high	|	[Cash flow - Financing ]  high  3year	|
|	138	|	1year	|	high	|	[Cash flow - Financing ]  high  1year	|
|	138	|	15year	|	low	|	[Cash flow - Financing ]  low  15year	|
|	138	|	5year	|	low	|	[Cash flow - Financing ]  low  5year	|
|	138	|	7year	|	low	|	[Cash flow - Financing ]  low  7year	|
|	138	|	10year	|	low	|	[Cash flow - Financing ]  low  10year	|
|	138	|	3year	|	low	|	[Cash flow - Financing ]  low  3year	|
|	138	|	1year	|	low	|	[Cash flow - Financing ]  low  1year	|
|	138	|	last	|	latest	|	[Cash flow - Financing ]  latest	|
|	138	|	15year	|	mean	|	[Cash flow - Financing ]  mean  15year	|
|	138	|	5year	|	mean	|	[Cash flow - Financing ]  mean  5year	|
|	138	|	7year	|	mean	|	[Cash flow - Financing ]  mean  7year	|
|	138	|	10year	|	mean	|	[Cash flow - Financing ]  mean  10year	|
|	138	|	3year	|	mean	|	[Cash flow - Financing ]  mean  3year	|
|	138	|	1year	|	mean	|	[Cash flow - Financing ]  mean  1year	|
|	138	|	15year	|	sum	|	[Cash flow - Financing ]  sum  15year	|
|	138	|	5year	|	sum	|	[Cash flow - Financing ]  sum  5year	|
|	138	|	7year	|	sum	|	[Cash flow - Financing ]  sum  7year	|
|	138	|	10year	|	sum	|	[Cash flow - Financing ]  sum  10year	|
|	138	|	3year	|	sum	|	[Cash flow - Financing ]  sum  3year	|
|	138	|	1year	|	sum	|	[Cash flow - Financing ]  sum  1year	|
|	138	|	15year	|	cagr	|	[Cash flow - Financing ]  cagr  15year	|
|	138	|	5year	|	cagr	|	[Cash flow - Financing ]  cagr  5year	|
|	138	|	7year	|	cagr	|	[Cash flow - Financing ]  cagr  7year	|
|	138	|	10year	|	cagr	|	[Cash flow - Financing ]  cagr  10year	|
|	138	|	3year	|	cagr	|	[Cash flow - Financing ]  cagr  3year	|
|	138	|	1year	|	cagr	|	[Cash flow - Financing ]  cagr  1year	|
|	138	|	last	|	psh	|	[Cash flow - Financing ]  psh	|
|	148	|	15year	|	high	|	[Ordinary Dividend Yield]  high  15year	|
|	148	|	5year	|	high	|	[Ordinary Dividend Yield]  high  5year	|
|	148	|	7year	|	high	|	[Ordinary Dividend Yield]  high  7year	|
|	148	|	10year	|	high	|	[Ordinary Dividend Yield]  high  10year	|
|	148	|	3year	|	high	|	[Ordinary Dividend Yield]  high  3year	|
|	148	|	1year	|	high	|	[Ordinary Dividend Yield]  high  1year	|
|	148	|	last	|	latest	|	[Ordinary Dividend Yield]  latest	|
|	148	|	15year	|	low	|	[Ordinary Dividend Yield]  low  15year	|
|	148	|	5year	|	low	|	[Ordinary Dividend Yield]  low  5year	|
|	148	|	7year	|	low	|	[Ordinary Dividend Yield]  low  7year	|
|	148	|	10year	|	low	|	[Ordinary Dividend Yield]  low  10year	|
|	148	|	3year	|	low	|	[Ordinary Dividend Yield]  low  3year	|
|	148	|	1year	|	low	|	[Ordinary Dividend Yield]  low  1year	|
|	148	|	15year	|	mean	|	[Ordinary Dividend Yield]  mean  15year	|
|	148	|	5year	|	mean	|	[Ordinary Dividend Yield]  mean  5year	|
|	148	|	7year	|	mean	|	[Ordinary Dividend Yield]  mean  7year	|
|	148	|	10year	|	mean	|	[Ordinary Dividend Yield]  mean  10year	|
|	148	|	3year	|	mean	|	[Ordinary Dividend Yield]  mean  3year	|
|	148	|	1year	|	mean	|	[Ordinary Dividend Yield]  mean  1year	|
|	148	|	15year	|	sum	|	[Ordinary Dividend Yield]  sum  15year	|
|	148	|	5year	|	sum	|	[Ordinary Dividend Yield]  sum  5year	|
|	148	|	7year	|	sum	|	[Ordinary Dividend Yield]  sum  7year	|
|	148	|	10year	|	sum	|	[Ordinary Dividend Yield]  sum  10year	|
|	148	|	3year	|	sum	|	[Ordinary Dividend Yield]  sum  3year	|
|	148	|	1year	|	sum	|	[Ordinary Dividend Yield]  sum  1year	|
|	148	|	15year	|	cagr	|	[Ordinary Dividend Yield]  cagr  15year	|
|	148	|	5year	|	cagr	|	[Ordinary Dividend Yield]  cagr  5year	|
|	148	|	7year	|	cagr	|	[Ordinary Dividend Yield]  cagr  7year	|
|	148	|	10year	|	cagr	|	[Ordinary Dividend Yield]  cagr  10year	|
|	148	|	3year	|	cagr	|	[Ordinary Dividend Yield]  cagr  3year	|
|	148	|	1year	|	cagr	|	[Ordinary Dividend Yield]  cagr  1year	|
|	15	|	15year	|	high	|	[EV/S]  high  15year	|
|	15	|	5year	|	high	|	[EV/S]  high  5year	|
|	15	|	7year	|	high	|	[EV/S]  high  7year	|
|	15	|	10year	|	high	|	[EV/S]  high  10year	|
|	15	|	3year	|	high	|	[EV/S]  high  3year	|
|	15	|	1year	|	high	|	[EV/S]  high  1year	|
|	15	|	last	|	latest	|	[EV/S]  latest	|
|	15	|	15year	|	low	|	[EV/S]  low  15year	|
|	15	|	5year	|	low	|	[EV/S]  low  5year	|
|	15	|	7year	|	low	|	[EV/S]  low  7year	|
|	15	|	10year	|	low	|	[EV/S]  low  10year	|
|	15	|	3year	|	low	|	[EV/S]  low  3year	|
|	15	|	1year	|	low	|	[EV/S]  low  1year	|
|	15	|	15year	|	mean	|	[EV/S]  mean  15year	|
|	15	|	5year	|	mean	|	[EV/S]  mean  5year	|
|	15	|	7year	|	mean	|	[EV/S]  mean  7year	|
|	15	|	10year	|	mean	|	[EV/S]  mean  10year	|
|	15	|	3year	|	mean	|	[EV/S]  mean  3year	|
|	15	|	1year	|	mean	|	[EV/S]  mean  1year	|
|	15	|	15year	|	cagr	|	[EV/S]  cagr  15year	|
|	15	|	5year	|	cagr	|	[EV/S]  cagr  5year	|
|	15	|	7year	|	cagr	|	[EV/S]  cagr  7year	|
|	15	|	10year	|	cagr	|	[EV/S]  cagr  10year	|
|	15	|	3year	|	cagr	|	[EV/S]  cagr  3year	|
|	15	|	1year	|	cagr	|	[EV/S]  cagr  1year	|
|	151	|	last	|	default	|	[Stock price] lastest close	|
|	151	|	1day	|	return	|	[Stock price] Performance 1day	|
|	151	|	15year	|	return	|	[Stock price] Performance 15year	|
|	151	|	5year	|	return	|	[Stock price] Performance 5year	|
|	151	|	1month	|	return	|	[Stock price] Performance 1month	|
|	151	|	7year	|	return	|	[Stock price] Performance 7year	|
|	151	|	6month	|	return	|	[Stock price] Performance 6month	|
|	151	|	10year	|	return	|	[Stock price] Performance 10year	|
|	151	|	3month	|	return	|	[Stock price] Performance 3month	|
|	151	|	3year	|	return	|	[Stock price] Performance 3year	|
|	151	|	1week	|	return	|	[Stock price] Performance 1week	|
|	151	|	1year	|	return	|	[Stock price] Performance 1year	|
|	152	|	15year	|	default	|	[Stock price] Total return 15year	|
|	152	|	5year	|	default	|	[Stock price] Total return 5year	|
|	152	|	7year	|	default	|	[Stock price] Total return 7year	|
|	152	|	10year	|	default	|	[Stock price] Total return 10year	|
|	152	|	3year	|	default	|	[Stock price] Total return 3year	|
|	152	|	1year	|	default	|	[Stock price] Total return 1year	|
|	153	|	1day	|	default	|	[Latest Price / High-Low]    1day	|
|	153	|	5year	|	default	|	[Latest Price / High-Low]    5year	|
|	153	|	1month	|	default	|	[Latest Price / High-Low]    1month	|
|	153	|	6month	|	default	|	[Latest Price / High-Low]    6month	|
|	153	|	3month	|	default	|	[Latest Price / High-Low]    3month	|
|	153	|	3year	|	default	|	[Latest Price / High-Low]    3year	|
|	153	|	1week	|	default	|	[Latest Price / High-Low]    1week	|
|	153	|	1year	|	default	|	[Latest Price / High-Low]    1year	|
|	153	|	1day	|	high	|	[Stock price] lastest high	|
|	153	|	5year	|	high	|	[Stock price] high 5year	|
|	153	|	1month	|	high	|	[Stock price] high 1month	|
|	153	|	6month	|	high	|	[Stock price] high 6month	|
|	153	|	3month	|	high	|	[Stock price] high 3month	|
|	153	|	3year	|	high	|	[Stock price] high 3year	|
|	153	|	1week	|	high	|	[Stock price] high 1week	|
|	153	|	1year	|	high	|	[Stock price] high 1 year	|
|	153	|	1day	|	low	|	[Stock price] lastest low	|
|	153	|	5year	|	low	|	[Stock price] low 5 year	|
|	153	|	1month	|	low	|	[Stock price] low 1 month	|
|	153	|	6month	|	low	|	[Stock price] low 6month	|
|	153	|	3month	|	low	|	[Stock price] low 3 month	|
|	153	|	3year	|	low	|	[Stock price] low 3year	|
|	153	|	1week	|	low	|	[Stock price] low 1week	|
|	153	|	1year	|	low	|	[Stock price] low 1year	|
|	311	|	50day	|	default	|	[Volatility H-L %]    50day	|
|	311	|	100day	|	default	|	[Volatility H-L %]    100day	|
|	311	|	10day	|	default	|	[Volatility H-L %]    10day	|
|	311	|	30day	|	default	|	[Volatility H-L %]    30day	|
|	311	|	20day	|	default	|	[Volatility H-L %]    20day	|
|	312	|	50day	|	default	|	[Volatility Standard deviation]  50day	|
|	312	|	100day	|	default	|	[Volatility Standard deviation]  100day	|
|	312	|	10day	|	default	|	[Volatility Standard deviation]  10day	|
|	312	|	30day	|	default	|	[Volatility Standard deviation]  30day	|
|	312	|	20day	|	default	|	[Volatility Standard deviation]  20day	|
|	313	|	last	|	mean	|	[Volume] latest	|
|	313	|	50day	|	mean	|	[Volume]  mean  50day	|
|	313	|	5day	|	mean	|	[Volume]  mean  5day	|
|	313	|	100day	|	mean	|	[Volume]  mean  100day	|
|	313	|	10day	|	mean	|	[Volume]  mean  10day	|
|	313	|	20day	|	mean	|	[Volume]  mean  20day	|
|	314	|	50day	|	growth	|	[Volume] trend 50day	|
|	314	|	5day	|	growth	|	[Volume] trend 5day	|
|	314	|	100day	|	growth	|	[Volume] trend 100day	|
|	314	|	10day	|	growth	|	[Volume] trend 10day	|
|	314	|	20day	|	growth	|	[Volume] trend 20day	|
|	315	|	1day	|	diff	|	[Price Gap] down 1day	|
|	315	|	50day	|	diff	|	[Price Gap] down 50day	|
|	315	|	5day	|	diff	|	[Price Gap] down 5day	|
|	315	|	100day	|	diff	|	[Price Gap] down 100day	|
|	315	|	10day	|	diff	|	[Price Gap] down 10day	|
|	315	|	30day	|	diff	|	[Price Gap] down 30day	|
|	316	|	1day	|	diff	|	[Price Gap] up 1day	|
|	316	|	50day	|	diff	|	[Price Gap] up 50day	|
|	316	|	5day	|	diff	|	[Price Gap] up 5day	|
|	316	|	100day	|	diff	|	[Price Gap] up 100day	|
|	316	|	10day	|	diff	|	[Price Gap] up 10day	|
|	316	|	30day	|	diff	|	[Price Gap] up 30day	|
|	317	|	50day	|	mean	|	[Moving Average]  mean  50day	|
|	317	|	5day	|	mean	|	[Moving Average]  mean  5day	|
|	317	|	100day	|	mean	|	[Moving Average]  mean  100day	|
|	317	|	70day	|	mean	|	[Moving Average]  mean  70day	|
|	317	|	10day	|	mean	|	[Moving Average]  mean  10day	|
|	317	|	20day	|	mean	|	[Moving Average]  mean  20day	|
|	317	|	200day	|	mean	|	[Moving Average]  mean  200day	|
|	318	|	50day	|	diff	|	[Last Stock Price / MA]  diff  50day	|
|	318	|	5day	|	diff	|	[Last Stock Price / MA]  diff  5day	|
|	318	|	100day	|	diff	|	[Last Stock Price / MA]  diff  100day	|
|	318	|	70day	|	diff	|	[Last Stock Price / MA]  diff  70day	|
|	318	|	10day	|	diff	|	[Last Stock Price / MA]  diff  10day	|
|	318	|	20day	|	diff	|	[Last Stock Price / MA]  diff  20day	|
|	318	|	200day	|	diff	|	[Last Stock Price / MA]  diff  200day	|
|	158	|	ma20ma50	|	diff	|	[MA / MA]  diff  ma20ma50	|
|	158	|	ma20ma70	|	diff	|	[MA / MA]  diff  ma20ma70	|
|	158	|	ma50ma200	|	diff	|	[MA / MA]  diff  ma50ma200	|
|	158	|	ma5ma20	|	diff	|	[MA / MA]  diff  ma5ma20	|
|	159	|	last	|	default	|	[RSI] 14day	|
|	16	|	15year	|	high	|	[E/EV (%)]  high  15year	|
|	16	|	5year	|	high	|	[E/EV (%)]  high  5year	|
|	16	|	7year	|	high	|	[E/EV (%)]  high  7year	|
|	16	|	10year	|	high	|	[E/EV (%)]  high  10year	|
|	16	|	3year	|	high	|	[E/EV (%)]  high  3year	|
|	16	|	1year	|	high	|	[E/EV (%)]  high  1year	|
|	16	|	last	|	latest	|	[E/EV (%)]  latest	|
|	16	|	15year	|	low	|	[E/EV (%)]  low  15year	|
|	16	|	5year	|	low	|	[E/EV (%)]  low  5year	|
|	16	|	7year	|	low	|	[E/EV (%)]  low  7year	|
|	16	|	10year	|	low	|	[E/EV (%)]  low  10year	|
|	16	|	3year	|	low	|	[E/EV (%)]  low  3year	|
|	16	|	1year	|	low	|	[E/EV (%)]  low  1year	|
|	16	|	15year	|	mean	|	[E/EV (%)]  mean  15year	|
|	16	|	5year	|	mean	|	[E/EV (%)]  mean  5year	|
|	16	|	7year	|	mean	|	[E/EV (%)]  mean  7year	|
|	16	|	10year	|	mean	|	[E/EV (%)]  mean  10year	|
|	16	|	3year	|	mean	|	[E/EV (%)]  mean  3year	|
|	16	|	1year	|	mean	|	[E/EV (%)]  mean  1year	|
|	16	|	15year	|	cagr	|	[E/EV (%)]  cagr  15year	|
|	16	|	5year	|	cagr	|	[E/EV (%)]  cagr  5year	|
|	16	|	7year	|	cagr	|	[E/EV (%)]  cagr  7year	|
|	16	|	10year	|	cagr	|	[E/EV (%)]  cagr  10year	|
|	16	|	3year	|	cagr	|	[E/EV (%)]  cagr  3year	|
|	16	|	1year	|	cagr	|	[E/EV (%)]  cagr  1year	|
|	160	|	1day	|	trend	|	[RSI]  trend  1day	|
|	160	|	5day	|	trend	|	[RSI]  trend  5day	|
|	160	|	7day	|	trend	|	[RSI]  trend  7day	|
|	160	|	3day	|	trend	|	[RSI]  trend  3day	|
|	161	|	last	|	mean	|	[Bollinger band]  middle	|
|	161	|	last	|	diff	|	[Bollinger band]  distance	|
|	161	|	last	|	over	|	[Bollinger band]  over	|
|	161	|	last	|	under	|	[Bollinger band]  under	|
|	321	|	last	|	diff	|	[Bollinger band]  diff	|
|	322	|	last	|	diff	|	[Last Stock Price / BB]  diff	|
|	163	|	last	|	rank	|	[Magic Formula]  rank	|
|	164	|	last	|	point	|	[Graham Strategy]  point 	|
|	165	|	last	|	point	|	[Dividend strategy]  point	|
|	307	|	last	|	default	|	[Adj. NCAV / share]	|
|	308	|	last	|	default	|	[NCAV/share]	|
|	309	|	last	|	default	|	[Adj. Price / NCAV]	|
|	310	|	last	|	default	|	[Price/NCAV]	|
|	167	|	last	|	point	|	[F-Score]  point	|
|	168	|	last	|	default	|	[Listing history] months	|
|	169	|	1day	|	return	|	[Stock price]  Relative performance  1day	|
|	169	|	15year	|	return	|	[Stock price]  Relative performance  15year	|
|	169	|	5year	|	return	|	[Stock price]  Relative performance  5year	|
|	169	|	1month	|	return	|	[Stock price]  Relative performance  1month	|
|	169	|	7year	|	return	|	[Stock price]  Relative performance  7year	|
|	169	|	6month	|	return	|	[Stock price]  Relative performance  6month	|
|	169	|	10year	|	return	|	[Stock price]  Relative performance  10year	|
|	169	|	3month	|	return	|	[Stock price]  Relative performance  3month	|
|	169	|	3year	|	return	|	[Stock price]  Relative performance  3year	|
|	169	|	1week	|	return	|	[Stock price]  Relative performance  1week	|
|	169	|	1year	|	return	|	[Stock price]  Relative performance  1year	|
|	17	|	15year	|	high	|	[EBIT/EV (%)]  high  15year	|
|	17	|	5year	|	high	|	[EBIT/EV (%)]  high  5year	|
|	17	|	7year	|	high	|	[EBIT/EV (%)]  high  7year	|
|	17	|	10year	|	high	|	[EBIT/EV (%)]  high  10year	|
|	17	|	3year	|	high	|	[EBIT/EV (%)]  high  3year	|
|	17	|	1year	|	high	|	[EBIT/EV (%)]  high  1year	|
|	17	|	last	|	latest	|	[EBIT/EV (%)]  latest	|
|	17	|	15year	|	low	|	[EBIT/EV (%)]  low  15year	|
|	17	|	5year	|	low	|	[EBIT/EV (%)]  low  5year	|
|	17	|	7year	|	low	|	[EBIT/EV (%)]  low  7year	|
|	17	|	10year	|	low	|	[EBIT/EV (%)]  low  10year	|
|	17	|	3year	|	low	|	[EBIT/EV (%)]  low  3year	|
|	17	|	1year	|	low	|	[EBIT/EV (%)]  low  1year	|
|	17	|	15year	|	mean	|	[EBIT/EV (%)]  mean  15year	|
|	17	|	5year	|	mean	|	[EBIT/EV (%)]  mean  5year	|
|	17	|	7year	|	mean	|	[EBIT/EV (%)]  mean  7year	|
|	17	|	10year	|	mean	|	[EBIT/EV (%)]  mean  10year	|
|	17	|	3year	|	mean	|	[EBIT/EV (%)]  mean  3year	|
|	17	|	1year	|	mean	|	[EBIT/EV (%)]  mean  1year	|
|	17	|	15year	|	cagr	|	[EBIT/EV (%)]  cagr  15year	|
|	17	|	5year	|	cagr	|	[EBIT/EV (%)]  cagr  5year	|
|	17	|	7year	|	cagr	|	[EBIT/EV (%)]  cagr  7year	|
|	17	|	10year	|	cagr	|	[EBIT/EV (%)]  cagr  10year	|
|	17	|	3year	|	cagr	|	[EBIT/EV (%)]  cagr  3year	|
|	17	|	1year	|	cagr	|	[EBIT/EV (%)]  cagr  1year	|
|	170	|	1day	|	diff	|	[Volume]  Relative volume  1day	|
|	170	|	50day	|	diff	|	[Volume]  Relative volume  50day	|
|	170	|	5day	|	diff	|	[Volume]  Relative volume  5day	|
|	170	|	10day	|	diff	|	[Volume]  Relative volume  10day	|
|	170	|	20day	|	diff	|	[Volume]  Relative volume  20day	|
|	171	|	last	|	sum	|	[F-Score & Graham]  sum	|
|	172	|	last	|	sum	|	[F-Score & Dividend]  sum	|
|	173	|	last	|	sum	|	[F-Score & Graham & Dividend]  sum	|
|	174	|	15year	|	stabil	|	[Earnings]   stabil  15year	|
|	174	|	5year	|	stabil	|	[Earnings]   stabil  5year	|
|	174	|	7year	|	stabil	|	[Earnings]   stabil  7year	|
|	174	|	10year	|	stabil	|	[Earnings]   stabil  10year	|
|	174	|	3year	|	stabil	|	[Earnings]   stabil  3year	|
|	175	|	15year	|	stabil	|	[EBIT]  stabil  15year	|
|	175	|	5year	|	stabil	|	[EBIT]  stabil  5year	|
|	175	|	7year	|	stabil	|	[EBIT]  stabil  7year	|
|	175	|	10year	|	stabil	|	[EBIT]  stabil  10year	|
|	175	|	3year	|	stabil	|	[EBIT]  stabil  3year	|
|	176	|	15year	|	stabil	|	[EBITDA]  stabil  15year	|
|	176	|	5year	|	stabil	|	[EBITDA]  stabil  5year	|
|	176	|	7year	|	stabil	|	[EBITDA]  stabil  7year	|
|	176	|	10year	|	stabil	|	[EBITDA]  stabil  10year	|
|	176	|	3year	|	stabil	|	[EBITDA]  stabil  3year	|
|	177	|	15year	|	stabil	|	[Dividends]   stabil  15year	|
|	177	|	5year	|	stabil	|	[Dividends]   stabil  5year	|
|	177	|	7year	|	stabil	|	[Dividends]   stabil  7year	|
|	177	|	10year	|	stabil	|	[Dividends]   stabil  10year	|
|	177	|	3year	|	stabil	|	[Dividends]   stabil  3year	|
|	178	|	15year	|	stabil	|	[Cash Flow Stability]  stabil  15year	|
|	178	|	5year	|	stabil	|	[Cash Flow Stability]  stabil  5year	|
|	178	|	7year	|	stabil	|	[Cash Flow Stability]  stabil  7year	|
|	178	|	10year	|	stabil	|	[Cash Flow Stability]  stabil  10year	|
|	178	|	3year	|	stabil	|	[Cash Flow Stability]  stabil  3year	|
|	179	|	15year	|	stabil	|	[Free Cash Flow]  stabil  15year	|
|	179	|	5year	|	stabil	|	[Free Cash Flow]  stabil  5year	|
|	179	|	7year	|	stabil	|	[Free Cash Flow]  stabil  7year	|
|	179	|	10year	|	stabil	|	[Free Cash Flow]  stabil  10year	|
|	179	|	3year	|	stabil	|	[Free Cash Flow]  stabil  3year	|
|	18	|	15year	|	high	|	[P/B-tang]  high  15year	|
|	18	|	5year	|	high	|	[P/B-tang]  high  5year	|
|	18	|	7year	|	high	|	[P/B-tang]  high  7year	|
|	18	|	10year	|	high	|	[P/B-tang]  high  10year	|
|	18	|	3year	|	high	|	[P/B-tang]  high  3year	|
|	18	|	1year	|	high	|	[P/B-tang]  high  1year	|
|	18	|	last	|	latest	|	[P/B-tang]  latest	|
|	18	|	15year	|	low	|	[P/B-tang]  low  15year	|
|	18	|	5year	|	low	|	[P/B-tang]  low  5year	|
|	18	|	7year	|	low	|	[P/B-tang]  low  7year	|
|	18	|	10year	|	low	|	[P/B-tang]  low  10year	|
|	18	|	3year	|	low	|	[P/B-tang]  low  3year	|
|	18	|	1year	|	low	|	[P/B-tang]  low  1year	|
|	18	|	15year	|	mean	|	[P/B-tang]  mean  15year	|
|	18	|	5year	|	mean	|	[P/B-tang]  mean  5year	|
|	18	|	7year	|	mean	|	[P/B-tang]  mean  7year	|
|	18	|	10year	|	mean	|	[P/B-tang]  mean  10year	|
|	18	|	3year	|	mean	|	[P/B-tang]  mean  3year	|
|	18	|	1year	|	mean	|	[P/B-tang]  mean  1year	|
|	18	|	15year	|	cagr	|	[P/B-tang]  cagr  15year	|
|	18	|	5year	|	cagr	|	[P/B-tang]  cagr  5year	|
|	18	|	7year	|	cagr	|	[P/B-tang]  cagr  7year	|
|	18	|	10year	|	cagr	|	[P/B-tang]  cagr  10year	|
|	18	|	3year	|	cagr	|	[P/B-tang]  cagr  3year	|
|	18	|	1year	|	cagr	|	[P/B-tang]  cagr  1year	|
|	180	|	last	|	default	|	[Number of days to next report]	|
|	181	|	last	|	default	|	[Number of days after update]	|
|	19	|	15year	|	high	|	[PEG]  high  15year	|
|	19	|	5year	|	high	|	[PEG]  high  5year	|
|	19	|	7year	|	high	|	[PEG]  high  7year	|
|	19	|	10year	|	high	|	[PEG]  high  10year	|
|	19	|	3year	|	high	|	[PEG]  high  3year	|
|	19	|	1year	|	high	|	[PEG]  high  1year	|
|	19	|	last	|	latest	|	[PEG]  latest	|
|	19	|	15year	|	low	|	[PEG]  low  15year	|
|	19	|	5year	|	low	|	[PEG]  low  5year	|
|	19	|	7year	|	low	|	[PEG]  low  7year	|
|	19	|	10year	|	low	|	[PEG]  low  10year	|
|	19	|	3year	|	low	|	[PEG]  low  3year	|
|	19	|	1year	|	low	|	[PEG]  low  1year	|
|	19	|	15year	|	mean	|	[PEG]  mean  15year	|
|	19	|	5year	|	mean	|	[PEG]  mean  5year	|
|	19	|	7year	|	mean	|	[PEG]  mean  7year	|
|	19	|	10year	|	mean	|	[PEG]  mean  10year	|
|	19	|	3year	|	mean	|	[PEG]  mean  3year	|
|	19	|	1year	|	mean	|	[PEG]  mean  1year	|
|	19	|	15year	|	cagr	|	[PEG]  cagr  15year	|
|	19	|	5year	|	cagr	|	[PEG]  cagr  5year	|
|	19	|	7year	|	cagr	|	[PEG]  cagr  7year	|
|	19	|	10year	|	cagr	|	[PEG]  cagr  10year	|
|	19	|	3year	|	cagr	|	[PEG]  cagr  3year	|
|	19	|	1year	|	cagr	|	[PEG]  cagr  1year	|
|	190	|	last	|	rank	|	[Net-nets]  rank	|
|	2	|	15year	|	high	|	[P/E]  high  15year	|
|	2	|	5year	|	high	|	[P/E]  high  5year	|
|	2	|	7year	|	high	|	[P/E]  high  7year	|
|	2	|	10year	|	high	|	[P/E]  high  10year	|
|	2	|	3year	|	high	|	[P/E]  high  3year	|
|	2	|	1year	|	high	|	[P/E]  high  1year	|
|	2	|	last	|	latest	|	[P/E]  latest	|
|	2	|	15year	|	low	|	[P/E]  low  15year	|
|	2	|	5year	|	low	|	[P/E]  low  5year	|
|	2	|	7year	|	low	|	[P/E]  low  7year	|
|	2	|	10year	|	low	|	[P/E]  low  10year	|
|	2	|	3year	|	low	|	[P/E]  low  3year	|
|	2	|	1year	|	low	|	[P/E]  low  1year	|
|	2	|	15year	|	mean	|	[P/E]  mean  15year	|
|	2	|	5year	|	mean	|	[P/E]  mean  5year	|
|	2	|	7year	|	mean	|	[P/E]  mean  7year	|
|	2	|	10year	|	mean	|	[P/E]  mean  10year	|
|	2	|	3year	|	mean	|	[P/E]  mean  3year	|
|	2	|	1year	|	mean	|	[P/E]  mean  1year	|
|	2	|	15year	|	cagr	|	[P/E]  cagr  15year	|
|	2	|	5year	|	cagr	|	[P/E]  cagr  5year	|
|	2	|	7year	|	cagr	|	[P/E]  cagr  7year	|
|	2	|	10year	|	cagr	|	[P/E]  cagr  10year	|
|	2	|	3year	|	cagr	|	[P/E]  cagr  3year	|
|	2	|	1year	|	cagr	|	[P/E]  cagr  1year	|
|	20	|	15year	|	high	|	[Dividend Payout]  high  15year	|
|	20	|	5year	|	high	|	[Dividend Payout]  high  5year	|
|	20	|	7year	|	high	|	[Dividend Payout]  high  7year	|
|	20	|	10year	|	high	|	[Dividend Payout]  high  10year	|
|	20	|	3year	|	high	|	[Dividend Payout]  high  3year	|
|	20	|	1year	|	high	|	[Dividend Payout]  high  1year	|
|	20	|	last	|	latest	|	[Dividend Payout]  latest	|
|	20	|	15year	|	low	|	[Dividend Payout]  low  15year	|
|	20	|	5year	|	low	|	[Dividend Payout]  low  5year	|
|	20	|	7year	|	low	|	[Dividend Payout]  low  7year	|
|	20	|	10year	|	low	|	[Dividend Payout]  low  10year	|
|	20	|	3year	|	low	|	[Dividend Payout]  low  3year	|
|	20	|	1year	|	low	|	[Dividend Payout]  low  1year	|
|	20	|	15year	|	mean	|	[Dividend Payout]  mean  15year	|
|	20	|	5year	|	mean	|	[Dividend Payout]  mean  5year	|
|	20	|	7year	|	mean	|	[Dividend Payout]  mean  7year	|
|	20	|	10year	|	mean	|	[Dividend Payout]  mean  10year	|
|	20	|	3year	|	mean	|	[Dividend Payout]  mean  3year	|
|	20	|	1year	|	mean	|	[Dividend Payout]  mean  1year	|
|	20	|	15year	|	cagr	|	[Dividend Payout]  cagr  15year	|
|	20	|	5year	|	cagr	|	[Dividend Payout]  cagr  5year	|
|	20	|	7year	|	cagr	|	[Dividend Payout]  cagr  7year	|
|	20	|	10year	|	cagr	|	[Dividend Payout]  cagr  10year	|
|	20	|	3year	|	cagr	|	[Dividend Payout]  cagr  3year	|
|	20	|	1year	|	cagr	|	[Dividend Payout]  cagr  1year	|
|	201	|	last	|	latest	|	[Next Reportdate]  latest	|
|	202	|	last	|	latest	|	[Updated Reportdate]  latest	|
|	203	|	last	|	latest	|	[OMXS30 Stockholm]  latest	|
|	204	|	last	|	latest	|	[OMXH25 Helsingfors]  latest	|
|	205	|	last	|	latest	|	[OMXC20 Köpenhamn]  latest	|
|	206	|	last	|	latest	|	[OSEBX25 Oslo]  latest	|
|	207	|	last	|	latest	|	[Short-Selling]  latest	|
|	208	|	last	|	mean	|	[Short-Selling]  average 1 week	|
|	209	|	last	|	mean	|	[Short-Selling]  average 2 weeks	|
|	21	|	15year	|	sum	|	[YieldOnCost]  sum  15year	|
|	21	|	5year	|	sum	|	[YieldOnCost]  sum  5year	|
|	21	|	7year	|	sum	|	[YieldOnCost]  sum  7year	|
|	21	|	10year	|	sum	|	[YieldOnCost]  sum  10year	|
|	21	|	3year	|	sum	|	[YieldOnCost]  sum  3year	|
|	21	|	1year	|	sum	|	[YieldOnCost]  sum  1year	|
|	210	|	last	|	mean	|	[Short-Selling]  average 1 months	|
|	211	|	last	|	diff	|	[Short-Selling]  change 1 week	|
|	212	|	last	|	diff	|	[Short-Selling]  change 1 months	|
|	213	|	last	|	sum	|	[Buyback] 1 month 	|
|	214	|	last	|	sum	|	[Buyback] 3 months	|
|	215	|	last	|	sum	|	[Buyback] 1 year	|
|	216	|	last	|	latest	|	[Investor]  holdings	|
|	217	|	last	|	latest	|	[Industrivärden]  holdings	|
|	218	|	last	|	latest	|	[Lundbergs]  holdings	|
|	219	|	last	|	latest	|	[Kinnevik]  holdings	|
|	220	|	last	|	latest	|	[Latour]  holdings	|
|	221	|	last	|	latest	|	[Svolder]  holdings	|
|	223	|	last	|	latest	|	[Creades]  holdings	|
|	224	|	last	|	latest	|	[Öresund]  holdings	|
|	225	|	last	|	latest	|	[Traction]  holdings	|
|	226	|	last	|	latest	|	[AllBright]  latest	|
|	227	|	last	|	latest	|	[AllBright]  previous	|
|	228	|	last	|	diff	|	[AllBright]  change	|
|	229	|	last	|	latest	|	[Insider] buy 1 week	|
|	23	|	last	|	latest	|	[FCF growth]  latest	|
|	23	|	last	|	quarter	|	[FCF growth]  quarter	|
|	23	|	15year	|	mean	|	[FCF growth]  mean  15year	|
|	23	|	5year	|	mean	|	[FCF growth]  mean  5year	|
|	23	|	7year	|	mean	|	[FCF growth]  mean  7year	|
|	23	|	10year	|	mean	|	[FCF growth]  mean  10year	|
|	23	|	3year	|	mean	|	[FCF growth]  mean  3year	|
|	23	|	1year	|	mean	|	[FCF growth]  mean  1year	|
|	23	|	15year	|	cagr	|	[FCF growth]  cagr  15year	|
|	23	|	5year	|	cagr	|	[FCF growth]  cagr  5year	|
|	23	|	7year	|	cagr	|	[FCF growth]  cagr  7year	|
|	23	|	10year	|	cagr	|	[FCF growth]  cagr  10year	|
|	23	|	3year	|	cagr	|	[FCF growth]  cagr  3year	|
|	23	|	1year	|	cagr	|	[FCF growth]  cagr  1year	|
|	230	|	last	|	latest	|	[Insider] buy 1 month	|
|	231	|	last	|	latest	|	[Insider] buy 3 months	|
|	232	|	last	|	latest	|	[Insider] buy 1 year	|
|	233	|	last	|	latest	|	[Insider] sell 1 week	|
|	234	|	last	|	latest	|	[Insider] sell 1 month	|
|	235	|	last	|	latest	|	[Insider] sell 3 months	|
|	236	|	last	|	latest	|	[Insider] sell 1 year	|
|	237	|	last	|	latest	|	[Insider] net 1 week	|
|	238	|	last	|	latest	|	[Insider] net 1 month	|
|	239	|	last	|	latest	|	[Insider] net 3 months	|
|	24	|	last	|	latest	|	[FCF margin]  latest	|
|	24	|	15year	|	mean	|	[FCF margin]  mean  15year	|
|	24	|	5year	|	mean	|	[FCF margin]  mean  5year	|
|	24	|	7year	|	mean	|	[FCF margin]  mean  7year	|
|	24	|	10year	|	mean	|	[FCF margin]  mean  10year	|
|	24	|	3year	|	mean	|	[FCF margin]  mean  3year	|
|	24	|	1year	|	mean	|	[FCF margin]  mean  1year	|
|	24	|	15year	|	cagr	|	[FCF margin]  cagr  15year	|
|	24	|	5year	|	cagr	|	[FCF margin]  cagr  5year	|
|	24	|	7year	|	cagr	|	[FCF margin]  cagr  7year	|
|	24	|	10year	|	cagr	|	[FCF margin]  cagr  10year	|
|	24	|	3year	|	cagr	|	[FCF margin]  cagr  3year	|
|	24	|	1year	|	cagr	|	[FCF margin]  cagr  1year	|
|	240	|	last	|	latest	|	[Insider] net 1 year	|
|	241	|	last	|	latest	|	[Shareholders]  largest holders	|
|	242	|	last	|	latest	|	[Shareholders]  second largest 	|
|	243	|	last	|	latest	|	[Shareholders]  third largest	|
|	244	|	last	|	latest	|	[Shareholders]  largest holders votes	|
|	245	|	last	|	latest	|	[Shareholders]  second largest votes	|
|	246	|	last	|	latest	|	[Shareholders]  third largest votes	|
|	247	|	last	|	latest	|	[Shareholders]  largest holders name	|
|	248	|	last	|	latest	|	[Shareholders]  second largest name	|
|	249	|	last	|	latest	|	[Shareholders]  third largest name	|
|	25	|	15year	|	high	|	[Capex %]  high  15year	|
|	25	|	5year	|	high	|	[Capex %]  high  5year	|
|	25	|	7year	|	high	|	[Capex %]  high  7year	|
|	25	|	10year	|	high	|	[Capex %]  high  10year	|
|	25	|	3year	|	high	|	[Capex %]  high  3year	|
|	25	|	1year	|	high	|	[Capex %]  high  1year	|
|	25	|	last	|	latest	|	[Capex %]  latest	|
|	25	|	15year	|	low	|	[Capex %]  low  15year	|
|	25	|	5year	|	low	|	[Capex %]  low  5year	|
|	25	|	7year	|	low	|	[Capex %]  low  7year	|
|	25	|	10year	|	low	|	[Capex %]  low  10year	|
|	25	|	3year	|	low	|	[Capex %]  low  3year	|
|	25	|	1year	|	low	|	[Capex %]  low  1year	|
|	25	|	15year	|	mean	|	[Capex %]  mean  15year	|
|	25	|	5year	|	mean	|	[Capex %]  mean  5year	|
|	25	|	7year	|	mean	|	[Capex %]  mean  7year	|
|	25	|	10year	|	mean	|	[Capex %]  mean  10year	|
|	25	|	3year	|	mean	|	[Capex %]  mean  3year	|
|	25	|	1year	|	mean	|	[Capex %]  mean  1year	|
|	25	|	15year	|	cagr	|	[Capex %]  cagr  15year	|
|	25	|	5year	|	cagr	|	[Capex %]  cagr  5year	|
|	25	|	7year	|	cagr	|	[Capex %]  cagr  7year	|
|	25	|	10year	|	cagr	|	[Capex %]  cagr  10year	|
|	25	|	3year	|	cagr	|	[Capex %]  cagr  3year	|
|	25	|	1year	|	cagr	|	[Capex %]  cagr  1year	|
|	250	|	last	|	latest	|	[Lannebo Sweden]  holdings	|
|	251	|	last	|	diff	|	[Lannebo Sweden]  change	|
|	252	|	last	|	latest	|	[Lannebo Smallcap]   holdings	|
|	253	|	last	|	diff	|	[Lannebo Smallcap]   change	|
|	254	|	last	|	latest	|	[Carnegie Sweden] holdings	|
|	255	|	last	|	diff	|	[Carnegie Sweden]  change	|
|	256	|	last	|	latest	|	[Carnegie Smallcap]  holdings	|
|	257	|	last	|	diff	|	[Carnegie Smallcap]  change	|
|	258	|	last	|	latest	|	[Didner & Gerge Aktiefond]  holdings	|
|	259	|	last	|	diff	|	[Didner & Gerge Aktiefond]  change	|
|	26	|	15year	|	high	|	[Dividend/FCF]  high  15year	|
|	26	|	5year	|	high	|	[Dividend/FCF]  high  5year	|
|	26	|	7year	|	high	|	[Dividend/FCF]  high  7year	|
|	26	|	10year	|	high	|	[Dividend/FCF]  high  10year	|
|	26	|	3year	|	high	|	[Dividend/FCF]  high  3year	|
|	26	|	1year	|	high	|	[Dividend/FCF]  high  1year	|
|	26	|	last	|	latest	|	[Dividend/FCF]  latest	|
|	26	|	15year	|	low	|	[Dividend/FCF]  low  15year	|
|	26	|	5year	|	low	|	[Dividend/FCF]  low  5year	|
|	26	|	7year	|	low	|	[Dividend/FCF]  low  7year	|
|	26	|	10year	|	low	|	[Dividend/FCF]  low  10year	|
|	26	|	3year	|	low	|	[Dividend/FCF]  low  3year	|
|	26	|	1year	|	low	|	[Dividend/FCF]  low  1year	|
|	26	|	15year	|	mean	|	[Dividend/FCF]  mean  15year	|
|	26	|	5year	|	mean	|	[Dividend/FCF]  mean  5year	|
|	26	|	7year	|	mean	|	[Dividend/FCF]  mean  7year	|
|	26	|	10year	|	mean	|	[Dividend/FCF]  mean  10year	|
|	26	|	3year	|	mean	|	[Dividend/FCF]  mean  3year	|
|	26	|	1year	|	mean	|	[Dividend/FCF]  mean  1year	|
|	26	|	15year	|	cagr	|	[Dividend/FCF]  cagr  15year	|
|	26	|	5year	|	cagr	|	[Dividend/FCF]  cagr  5year	|
|	26	|	7year	|	cagr	|	[Dividend/FCF]  cagr  7year	|
|	26	|	10year	|	cagr	|	[Dividend/FCF]  cagr  10year	|
|	26	|	3year	|	cagr	|	[Dividend/FCF]  cagr  3year	|
|	26	|	1year	|	cagr	|	[Dividend/FCF]  cagr  1year	|
|	260	|	last	|	latest	|	[Didner & Gerge Smallcap]  holdings	|
|	261	|	last	|	latest	|	[Didner & Gerge Smallcap]  change	|
|	262	|	last	|	latest	|	[Didner & Gerge Microcap]  holdings	|
|	263	|	last	|	latest	|	[Didner & Gerge Microcap]  change	|
|	264	|	last	|	latest	|	[Spiltan Sweden] holdings	|
|	265	|	last	|	latest	|	[Spiltan Sweden]  change	|
|	266	|	last	|	latest	|	[Spiltan Dalarna] holdings	|
|	267	|	last	|	latest	|	[Spiltan Dalarna]  change	|
|	268	|	last	|	latest	|	[Spiltan Smaland] holdings	|
|	269	|	last	|	latest	|	[Spiltan Smaland]  change	|
|	27	|	15year	|	high	|	[Earnings/FCF]  high  15year	|
|	27	|	5year	|	high	|	[Earnings/FCF]  high  5year	|
|	27	|	7year	|	high	|	[Earnings/FCF]  high  7year	|
|	27	|	10year	|	high	|	[Earnings/FCF]  high  10year	|
|	27	|	3year	|	high	|	[Earnings/FCF]  high  3year	|
|	27	|	1year	|	high	|	[Earnings/FCF]  high  1year	|
|	27	|	last	|	latest	|	[Earnings/FCF]  latest	|
|	27	|	15year	|	low	|	[Earnings/FCF]  low  15year	|
|	27	|	5year	|	low	|	[Earnings/FCF]  low  5year	|
|	27	|	7year	|	low	|	[Earnings/FCF]  low  7year	|
|	27	|	10year	|	low	|	[Earnings/FCF]  low  10year	|
|	27	|	3year	|	low	|	[Earnings/FCF]  low  3year	|
|	27	|	1year	|	low	|	[Earnings/FCF]  low  1year	|
|	27	|	15year	|	mean	|	[Earnings/FCF]  mean  15year	|
|	27	|	5year	|	mean	|	[Earnings/FCF]  mean  5year	|
|	27	|	7year	|	mean	|	[Earnings/FCF]  mean  7year	|
|	27	|	10year	|	mean	|	[Earnings/FCF]  mean  10year	|
|	27	|	3year	|	mean	|	[Earnings/FCF]  mean  3year	|
|	27	|	1year	|	mean	|	[Earnings/FCF]  mean  1year	|
|	27	|	15year	|	cagr	|	[Earnings/FCF]  cagr  15year	|
|	27	|	5year	|	cagr	|	[Earnings/FCF]  cagr  5year	|
|	27	|	7year	|	cagr	|	[Earnings/FCF]  cagr  7year	|
|	27	|	10year	|	cagr	|	[Earnings/FCF]  cagr  10year	|
|	27	|	3year	|	cagr	|	[Earnings/FCF]  cagr  3year	|
|	27	|	1year	|	cagr	|	[Earnings/FCF]  cagr  1year	|
|	270	|	last	|	latest	|	[Avanza Zero]  holdings	|
|	271	|	last	|	latest	|	[Avanza Zero]  change	|
|	272	|	last	|	latest	|	[Nordnet Superfond]  holdings	|
|	273	|	last	|	latest	|	[Nordnet Superfond]  change	|
|	274	|	last	|	latest	|	[Investmentcompany]  net assets value	|
|	275	|	last	|	latest	|	[Investmentcompany]  discount	|
|	276	|	last	|	latest	|	[Investmentcompany]  discount change 3 month	|
|	277	|	last	|	latest	|	[Real Estate] net assets value	|
|	278	|	last	|	latest	|	[Real Estate] interest coverage ratio	|
|	279	|	last	|	latest	|	[Real Estate]  loan-to-value-ratio	|
|	28	|	15year	|	high	|	[Gross margin]  high  15year	|
|	28	|	5year	|	high	|	[Gross margin]  high  5year	|
|	28	|	7year	|	high	|	[Gross margin]  high  7year	|
|	28	|	10year	|	high	|	[Gross margin]  high  10year	|
|	28	|	3year	|	high	|	[Gross margin]  high  3year	|
|	28	|	1year	|	high	|	[Gross margin]  high  1year	|
|	28	|	last	|	latest	|	[Gross margin]  latest	|
|	28	|	15year	|	low	|	[Gross margin]  low  15year	|
|	28	|	5year	|	low	|	[Gross margin]  low  5year	|
|	28	|	7year	|	low	|	[Gross margin]  low  7year	|
|	28	|	10year	|	low	|	[Gross margin]  low  10year	|
|	28	|	3year	|	low	|	[Gross margin]  low  3year	|
|	28	|	1year	|	low	|	[Gross margin]  low  1year	|
|	28	|	15year	|	mean	|	[Gross margin]  mean  15year	|
|	28	|	5year	|	mean	|	[Gross margin]  mean  5year	|
|	28	|	7year	|	mean	|	[Gross margin]  mean  7year	|
|	28	|	10year	|	mean	|	[Gross margin]  mean  10year	|
|	28	|	3year	|	mean	|	[Gross margin]  mean  3year	|
|	28	|	1year	|	mean	|	[Gross margin]  mean  1year	|
|	28	|	15year	|	cagr	|	[Gross margin]  cagr  15year	|
|	28	|	5year	|	cagr	|	[Gross margin]  cagr  5year	|
|	28	|	7year	|	cagr	|	[Gross margin]  cagr  7year	|
|	28	|	10year	|	cagr	|	[Gross margin]  cagr  10year	|
|	28	|	3year	|	cagr	|	[Gross margin]  cagr  3year	|
|	28	|	1year	|	cagr	|	[Gross margin]  cagr  1year	|
|	280	|	last	|	latest	|	[Real Estate]  occupancy rate	|
|	281	|	last	|	latest	|	[Real Estate] net operating income million	|
|	282	|	last	|	latest	|	[Real Estate] net operating income per share	|
|	283	|	last	|	latest	|	[Real Estate] net operating margin	|
|	284	|	last	|	latest	|	[Real Estate]  property profit million	|
|	285	|	last	|	latest	|	[Real Estate]  property profit per share	|
|	286	|	last	|	latest	|	[Real Estate]  property profit margin	|
|	287	|	last	|	latest	|	[Real Estate]  nav discount	|
|	288	|	last	|	latest	|	[Real Estate]  P / net operating	|
|	289	|	last	|	latest	|	[Real Estate]  P / property profit	|
|	29	|	15year	|	high	|	[Operating margin]  high  15year	|
|	29	|	5year	|	high	|	[Operating margin]  high  5year	|
|	29	|	7year	|	high	|	[Operating margin]  high  7year	|
|	29	|	10year	|	high	|	[Operating margin]  high  10year	|
|	29	|	3year	|	high	|	[Operating margin]  high  3year	|
|	29	|	1year	|	high	|	[Operating margin]  high  1year	|
|	29	|	last	|	latest	|	[Operating margin]  latest	|
|	29	|	15year	|	low	|	[Operating margin]  low  15year	|
|	29	|	5year	|	low	|	[Operating margin]  low  5year	|
|	29	|	7year	|	low	|	[Operating margin]  low  7year	|
|	29	|	10year	|	low	|	[Operating margin]  low  10year	|
|	29	|	3year	|	low	|	[Operating margin]  low  3year	|
|	29	|	1year	|	low	|	[Operating margin]  low  1year	|
|	29	|	15year	|	mean	|	[Operating margin]  mean  15year	|
|	29	|	5year	|	mean	|	[Operating margin]  mean  5year	|
|	29	|	7year	|	mean	|	[Operating margin]  mean  7year	|
|	29	|	10year	|	mean	|	[Operating margin]  mean  10year	|
|	29	|	3year	|	mean	|	[Operating margin]  mean  3year	|
|	29	|	1year	|	mean	|	[Operating margin]  mean  1year	|
|	29	|	15year	|	cagr	|	[Operating margin]  cagr  15year	|
|	29	|	5year	|	cagr	|	[Operating margin]  cagr  5year	|
|	29	|	7year	|	cagr	|	[Operating margin]  cagr  7year	|
|	29	|	10year	|	cagr	|	[Operating margin]  cagr  10year	|
|	29	|	3year	|	cagr	|	[Operating margin]  cagr  3year	|
|	29	|	1year	|	cagr	|	[Operating margin]  cagr  1year	|
|	290	|	last	|	latest	|	[Banks]  C/I-Ratio	|
|	291	|	last	|	latest	|	[Banks]  Credit losses	|
|	292	|	last	|	latest	|	[Banks]  Common Equity Tier 1	|
|	293	|	last	|	latest	|	[Banks]  Tier 1 capital	|
|	294	|	last	|	latest	|	[Banks]  Capital adequacy	|
|	295	|	last	|	latest	|	[Banks]  Deposits / Lendings	|
|	296	|	last	|	latest	|	[Banks]  Liquidity Coverage Ratio (LCR)	|
|	3	|	15year	|	high	|	[P/S]  high  15year	|
|	3	|	5year	|	high	|	[P/S]  high  5year	|
|	3	|	7year	|	high	|	[P/S]  high  7year	|
|	3	|	10year	|	high	|	[P/S]  high  10year	|
|	3	|	3year	|	high	|	[P/S]  high  3year	|
|	3	|	1year	|	high	|	[P/S]  high  1year	|
|	3	|	last	|	latest	|	[P/S]  latest	|
|	3	|	15year	|	low	|	[P/S]  low  15year	|
|	3	|	5year	|	low	|	[P/S]  low  5year	|
|	3	|	7year	|	low	|	[P/S]  low  7year	|
|	3	|	10year	|	low	|	[P/S]  low  10year	|
|	3	|	3year	|	low	|	[P/S]  low  3year	|
|	3	|	1year	|	low	|	[P/S]  low  1year	|
|	3	|	15year	|	mean	|	[P/S]  mean  15year	|
|	3	|	5year	|	mean	|	[P/S]  mean  5year	|
|	3	|	7year	|	mean	|	[P/S]  mean  7year	|
|	3	|	10year	|	mean	|	[P/S]  mean  10year	|
|	3	|	3year	|	mean	|	[P/S]  mean  3year	|
|	3	|	1year	|	mean	|	[P/S]  mean  1year	|
|	3	|	15year	|	cagr	|	[P/S]  cagr  15year	|
|	3	|	5year	|	cagr	|	[P/S]  cagr  5year	|
|	3	|	7year	|	cagr	|	[P/S]  cagr  7year	|
|	3	|	10year	|	cagr	|	[P/S]  cagr  10year	|
|	3	|	3year	|	cagr	|	[P/S]  cagr  3year	|
|	3	|	1year	|	cagr	|	[P/S]  cagr  1year	|
|	30	|	15year	|	high	|	[Profit margin]  high  15year	|
|	30	|	5year	|	high	|	[Profit margin]  high  5year	|
|	30	|	7year	|	high	|	[Profit margin]  high  7year	|
|	30	|	10year	|	high	|	[Profit margin]  high  10year	|
|	30	|	3year	|	high	|	[Profit margin]  high  3year	|
|	30	|	1year	|	high	|	[Profit margin]  high  1year	|
|	30	|	last	|	latest	|	[Profit margin]  latest	|
|	30	|	15year	|	low	|	[Profit margin]  low  15year	|
|	30	|	5year	|	low	|	[Profit margin]  low  5year	|
|	30	|	7year	|	low	|	[Profit margin]  low  7year	|
|	30	|	10year	|	low	|	[Profit margin]  low  10year	|
|	30	|	3year	|	low	|	[Profit margin]  low  3year	|
|	30	|	1year	|	low	|	[Profit margin]  low  1year	|
|	30	|	15year	|	mean	|	[Profit margin]  mean  15year	|
|	30	|	5year	|	mean	|	[Profit margin]  mean  5year	|
|	30	|	7year	|	mean	|	[Profit margin]  mean  7year	|
|	30	|	10year	|	mean	|	[Profit margin]  mean  10year	|
|	30	|	3year	|	mean	|	[Profit margin]  mean  3year	|
|	30	|	1year	|	mean	|	[Profit margin]  mean  1year	|
|	30	|	15year	|	cagr	|	[Profit margin]  cagr  15year	|
|	30	|	5year	|	cagr	|	[Profit margin]  cagr  5year	|
|	30	|	7year	|	cagr	|	[Profit margin]  cagr  7year	|
|	30	|	10year	|	cagr	|	[Profit margin]  cagr  10year	|
|	30	|	3year	|	cagr	|	[Profit margin]  cagr  3year	|
|	30	|	1year	|	cagr	|	[Profit margin]  cagr  1year	|
|	31	|	15year	|	high	|	[FCF margin]  high  15year	|
|	31	|	5year	|	high	|	[FCF margin]  high  5year	|
|	31	|	7year	|	high	|	[FCF margin]  high  7year	|
|	31	|	10year	|	high	|	[FCF margin]  high  10year	|
|	31	|	3year	|	high	|	[FCF margin]  high  3year	|
|	31	|	1year	|	high	|	[FCF margin]  high  1year	|
|	31	|	last	|	latest	|	[FCF margin]  latest	|
|	31	|	15year	|	low	|	[FCF margin]  low  15year	|
|	31	|	5year	|	low	|	[FCF margin]  low  5year	|
|	31	|	7year	|	low	|	[FCF margin]  low  7year	|
|	31	|	10year	|	low	|	[FCF margin]  low  10year	|
|	31	|	3year	|	low	|	[FCF margin]  low  3year	|
|	31	|	1year	|	low	|	[FCF margin]  low  1year	|
|	31	|	15year	|	mean	|	[FCF margin]  mean  15year	|
|	31	|	5year	|	mean	|	[FCF margin]  mean  5year	|
|	31	|	7year	|	mean	|	[FCF margin]  mean  7year	|
|	31	|	10year	|	mean	|	[FCF margin]  mean  10year	|
|	31	|	3year	|	mean	|	[FCF margin]  mean  3year	|
|	31	|	1year	|	mean	|	[FCF margin]  mean  1year	|
|	31	|	15year	|	cagr	|	[FCF margin]  cagr  15year	|
|	31	|	5year	|	cagr	|	[FCF margin]  cagr  5year	|
|	31	|	7year	|	cagr	|	[FCF margin]  cagr  7year	|
|	31	|	10year	|	cagr	|	[FCF margin]  cagr  10year	|
|	31	|	3year	|	cagr	|	[FCF margin]  cagr  3year	|
|	31	|	1year	|	cagr	|	[FCF margin]  cagr  1year	|
|	32	|	15year	|	high	|	[EBITDA margin]  high  15year	|
|	32	|	5year	|	high	|	[EBITDA margin]  high  5year	|
|	32	|	7year	|	high	|	[EBITDA margin]  high  7year	|
|	32	|	10year	|	high	|	[EBITDA margin]  high  10year	|
|	32	|	3year	|	high	|	[EBITDA margin]  high  3year	|
|	32	|	1year	|	high	|	[EBITDA margin]  high  1year	|
|	32	|	last	|	latest	|	[EBITDA margin]  latest	|
|	32	|	15year	|	low	|	[EBITDA margin]  low  15year	|
|	32	|	5year	|	low	|	[EBITDA margin]  low  5year	|
|	32	|	7year	|	low	|	[EBITDA margin]  low  7year	|
|	32	|	10year	|	low	|	[EBITDA margin]  low  10year	|
|	32	|	3year	|	low	|	[EBITDA margin]  low  3year	|
|	32	|	1year	|	low	|	[EBITDA margin]  low  1year	|
|	32	|	15year	|	mean	|	[EBITDA margin]  mean  15year	|
|	32	|	5year	|	mean	|	[EBITDA margin]  mean  5year	|
|	32	|	7year	|	mean	|	[EBITDA margin]  mean  7year	|
|	32	|	10year	|	mean	|	[EBITDA margin]  mean  10year	|
|	32	|	3year	|	mean	|	[EBITDA margin]  mean  3year	|
|	32	|	1year	|	mean	|	[EBITDA margin]  mean  1year	|
|	32	|	15year	|	cagr	|	[EBITDA margin]  cagr  15year	|
|	32	|	5year	|	cagr	|	[EBITDA margin]  cagr  5year	|
|	32	|	7year	|	cagr	|	[EBITDA margin]  cagr  7year	|
|	32	|	10year	|	cagr	|	[EBITDA margin]  cagr  10year	|
|	32	|	3year	|	cagr	|	[EBITDA margin]  cagr  3year	|
|	32	|	1year	|	cagr	|	[EBITDA margin]  cagr  1year	|
|	33	|	15year	|	high	|	[Return on Equity ]  high  15year	|
|	33	|	5year	|	high	|	[Return on Equity ]  high  5year	|
|	33	|	7year	|	high	|	[Return on Equity ]  high  7year	|
|	33	|	10year	|	high	|	[Return on Equity ]  high  10year	|
|	33	|	3year	|	high	|	[Return on Equity ]  high  3year	|
|	33	|	1year	|	high	|	[Return on Equity ]  high  1year	|
|	33	|	last	|	latest	|	[Return on Equity ]  latest	|
|	33	|	15year	|	low	|	[Return on Equity ]  low  15year	|
|	33	|	5year	|	low	|	[Return on Equity ]  low  5year	|
|	33	|	7year	|	low	|	[Return on Equity ]  low  7year	|
|	33	|	10year	|	low	|	[Return on Equity ]  low  10year	|
|	33	|	3year	|	low	|	[Return on Equity ]  low  3year	|
|	33	|	1year	|	low	|	[Return on Equity ]  low  1year	|
|	33	|	15year	|	mean	|	[Return on Equity ]  mean  15year	|
|	33	|	5year	|	mean	|	[Return on Equity ]  mean  5year	|
|	33	|	7year	|	mean	|	[Return on Equity ]  mean  7year	|
|	33	|	10year	|	mean	|	[Return on Equity ]  mean  10year	|
|	33	|	3year	|	mean	|	[Return on Equity ]  mean  3year	|
|	33	|	1year	|	mean	|	[Return on Equity ]  mean  1year	|
|	33	|	15year	|	cagr	|	[Return on Equity ]  cagr  15year	|
|	33	|	5year	|	cagr	|	[Return on Equity ]  cagr  5year	|
|	33	|	7year	|	cagr	|	[Return on Equity ]  cagr  7year	|
|	33	|	10year	|	cagr	|	[Return on Equity ]  cagr  10year	|
|	33	|	3year	|	cagr	|	[Return on Equity ]  cagr  3year	|
|	33	|	1year	|	cagr	|	[Return on Equity ]  cagr  1year	|
|	34	|	15year	|	high	|	[Return on Assets]  high  15year	|
|	34	|	5year	|	high	|	[Return on Assets]  high  5year	|
|	34	|	7year	|	high	|	[Return on Assets]  high  7year	|
|	34	|	10year	|	high	|	[Return on Assets]  high  10year	|
|	34	|	3year	|	high	|	[Return on Assets]  high  3year	|
|	34	|	1year	|	high	|	[Return on Assets]  high  1year	|
|	34	|	last	|	latest	|	[Return on Assets]  latest	|
|	34	|	15year	|	low	|	[Return on Assets]  low  15year	|
|	34	|	5year	|	low	|	[Return on Assets]  low  5year	|
|	34	|	7year	|	low	|	[Return on Assets]  low  7year	|
|	34	|	10year	|	low	|	[Return on Assets]  low  10year	|
|	34	|	3year	|	low	|	[Return on Assets]  low  3year	|
|	34	|	1year	|	low	|	[Return on Assets]  low  1year	|
|	34	|	15year	|	mean	|	[Return on Assets]  mean  15year	|
|	34	|	5year	|	mean	|	[Return on Assets]  mean  5year	|
|	34	|	7year	|	mean	|	[Return on Assets]  mean  7year	|
|	34	|	10year	|	mean	|	[Return on Assets]  mean  10year	|
|	34	|	3year	|	mean	|	[Return on Assets]  mean  3year	|
|	34	|	1year	|	mean	|	[Return on Assets]  mean  1year	|
|	34	|	15year	|	cagr	|	[Return on Assets]  cagr  15year	|
|	34	|	5year	|	cagr	|	[Return on Assets]  cagr  5year	|
|	34	|	7year	|	cagr	|	[Return on Assets]  cagr  7year	|
|	34	|	10year	|	cagr	|	[Return on Assets]  cagr  10year	|
|	34	|	3year	|	cagr	|	[Return on Assets]  cagr  3year	|
|	34	|	1year	|	cagr	|	[Return on Assets]  cagr  1year	|
|	35	|	15year	|	high	|	[Return on tangible assets ]  high  15year	|
|	35	|	5year	|	high	|	[Return on tangible assets ]  high  5year	|
|	35	|	7year	|	high	|	[Return on tangible assets ]  high  7year	|
|	35	|	10year	|	high	|	[Return on tangible assets ]  high  10year	|
|	35	|	3year	|	high	|	[Return on tangible assets ]  high  3year	|
|	35	|	1year	|	high	|	[Return on tangible assets ]  high  1year	|
|	35	|	last	|	latest	|	[Return on tangible assets ]  latest	|
|	35	|	15year	|	low	|	[Return on tangible assets ]  low  15year	|
|	35	|	5year	|	low	|	[Return on tangible assets ]  low  5year	|
|	35	|	7year	|	low	|	[Return on tangible assets ]  low  7year	|
|	35	|	10year	|	low	|	[Return on tangible assets ]  low  10year	|
|	35	|	3year	|	low	|	[Return on tangible assets ]  low  3year	|
|	35	|	1year	|	low	|	[Return on tangible assets ]  low  1year	|
|	35	|	15year	|	mean	|	[Return on tangible assets ]  mean  15year	|
|	35	|	5year	|	mean	|	[Return on tangible assets ]  mean  5year	|
|	35	|	7year	|	mean	|	[Return on tangible assets ]  mean  7year	|
|	35	|	10year	|	mean	|	[Return on tangible assets ]  mean  10year	|
|	35	|	3year	|	mean	|	[Return on tangible assets ]  mean  3year	|
|	35	|	1year	|	mean	|	[Return on tangible assets ]  mean  1year	|
|	35	|	15year	|	cagr	|	[Return on tangible assets ]  cagr  15year	|
|	35	|	5year	|	cagr	|	[Return on tangible assets ]  cagr  5year	|
|	35	|	7year	|	cagr	|	[Return on tangible assets ]  cagr  7year	|
|	35	|	10year	|	cagr	|	[Return on tangible assets ]  cagr  10year	|
|	35	|	3year	|	cagr	|	[Return on tangible assets ]  cagr  3year	|
|	35	|	1year	|	cagr	|	[Return on tangible assets ]  cagr  1year	|
|	36	|	15year	|	high	|	[Return on Capital]  high  15year	|
|	36	|	5year	|	high	|	[Return on Capital]  high  5year	|
|	36	|	7year	|	high	|	[Return on Capital]  high  7year	|
|	36	|	10year	|	high	|	[Return on Capital]  high  10year	|
|	36	|	3year	|	high	|	[Return on Capital]  high  3year	|
|	36	|	1year	|	high	|	[Return on Capital]  high  1year	|
|	36	|	last	|	latest	|	[Return on Capital]  latest	|
|	36	|	15year	|	low	|	[Return on Capital]  low  15year	|
|	36	|	5year	|	low	|	[Return on Capital]  low  5year	|
|	36	|	7year	|	low	|	[Return on Capital]  low  7year	|
|	36	|	10year	|	low	|	[Return on Capital]  low  10year	|
|	36	|	3year	|	low	|	[Return on Capital]  low  3year	|
|	36	|	1year	|	low	|	[Return on Capital]  low  1year	|
|	36	|	15year	|	mean	|	[Return on Capital]  mean  15year	|
|	36	|	5year	|	mean	|	[Return on Capital]  mean  5year	|
|	36	|	7year	|	mean	|	[Return on Capital]  mean  7year	|
|	36	|	10year	|	mean	|	[Return on Capital]  mean  10year	|
|	36	|	3year	|	mean	|	[Return on Capital]  mean  3year	|
|	36	|	1year	|	mean	|	[Return on Capital]  mean  1year	|
|	36	|	15year	|	cagr	|	[Return on Capital]  cagr  15year	|
|	36	|	5year	|	cagr	|	[Return on Capital]  cagr  5year	|
|	36	|	7year	|	cagr	|	[Return on Capital]  cagr  7year	|
|	36	|	10year	|	cagr	|	[Return on Capital]  cagr  10year	|
|	36	|	3year	|	cagr	|	[Return on Capital]  cagr  3year	|
|	36	|	1year	|	cagr	|	[Return on Capital]  cagr  1year	|
|	37	|	15year	|	high	|	[Return on Invested capital]  high  15year	|
|	37	|	5year	|	high	|	[Return on Invested capital]  high  5year	|
|	37	|	7year	|	high	|	[Return on Invested capital]  high  7year	|
|	37	|	10year	|	high	|	[Return on Invested capital]  high  10year	|
|	37	|	3year	|	high	|	[Return on Invested capital]  high  3year	|
|	37	|	1year	|	high	|	[Return on Invested capital]  high  1year	|
|	37	|	last	|	latest	|	[Return on Invested capital]  latest	|
|	37	|	15year	|	low	|	[Return on Invested capital]  low  15year	|
|	37	|	5year	|	low	|	[Return on Invested capital]  low  5year	|
|	37	|	7year	|	low	|	[Return on Invested capital]  low  7year	|
|	37	|	10year	|	low	|	[Return on Invested capital]  low  10year	|
|	37	|	3year	|	low	|	[Return on Invested capital]  low  3year	|
|	37	|	1year	|	low	|	[Return on Invested capital]  low  1year	|
|	37	|	15year	|	mean	|	[Return on Invested capital]  mean  15year	|
|	37	|	5year	|	mean	|	[Return on Invested capital]  mean  5year	|
|	37	|	7year	|	mean	|	[Return on Invested capital]  mean  7year	|
|	37	|	10year	|	mean	|	[Return on Invested capital]  mean  10year	|
|	37	|	3year	|	mean	|	[Return on Invested capital]  mean  3year	|
|	37	|	1year	|	mean	|	[Return on Invested capital]  mean  1year	|
|	37	|	15year	|	cagr	|	[Return on Invested capital]  cagr  15year	|
|	37	|	5year	|	cagr	|	[Return on Invested capital]  cagr  5year	|
|	37	|	7year	|	cagr	|	[Return on Invested capital]  cagr  7year	|
|	37	|	10year	|	cagr	|	[Return on Invested capital]  cagr  10year	|
|	37	|	3year	|	cagr	|	[Return on Invested capital]  cagr  3year	|
|	37	|	1year	|	cagr	|	[Return on Invested capital]  cagr  1year	|
|	38	|	15year	|	high	|	[Assets Turnover]  high  15year	|
|	38	|	5year	|	high	|	[Assets Turnover]  high  5year	|
|	38	|	7year	|	high	|	[Assets Turnover]  high  7year	|
|	38	|	10year	|	high	|	[Assets Turnover]  high  10year	|
|	38	|	3year	|	high	|	[Assets Turnover]  high  3year	|
|	38	|	1year	|	high	|	[Assets Turnover]  high  1year	|
|	38	|	last	|	latest	|	[Assets Turnover]  latest	|
|	38	|	15year	|	low	|	[Assets Turnover]  low  15year	|
|	38	|	5year	|	low	|	[Assets Turnover]  low  5year	|
|	38	|	7year	|	low	|	[Assets Turnover]  low  7year	|
|	38	|	10year	|	low	|	[Assets Turnover]  low  10year	|
|	38	|	3year	|	low	|	[Assets Turnover]  low  3year	|
|	38	|	1year	|	low	|	[Assets Turnover]  low  1year	|
|	38	|	15year	|	mean	|	[Assets Turnover]  mean  15year	|
|	38	|	5year	|	mean	|	[Assets Turnover]  mean  5year	|
|	38	|	7year	|	mean	|	[Assets Turnover]  mean  7year	|
|	38	|	10year	|	mean	|	[Assets Turnover]  mean  10year	|
|	38	|	3year	|	mean	|	[Assets Turnover]  mean  3year	|
|	38	|	1year	|	mean	|	[Assets Turnover]  mean  1year	|
|	38	|	15year	|	cagr	|	[Assets Turnover]  cagr  15year	|
|	38	|	5year	|	cagr	|	[Assets Turnover]  cagr  5year	|
|	38	|	7year	|	cagr	|	[Assets Turnover]  cagr  7year	|
|	38	|	10year	|	cagr	|	[Assets Turnover]  cagr  10year	|
|	38	|	3year	|	cagr	|	[Assets Turnover]  cagr  3year	|
|	38	|	1year	|	cagr	|	[Assets Turnover]  cagr  1year	|
|	39	|	15year	|	high	|	[Equity ratio]  high  15year	|
|	39	|	5year	|	high	|	[Equity ratio]  high  5year	|
|	39	|	7year	|	high	|	[Equity ratio]  high  7year	|
|	39	|	10year	|	high	|	[Equity ratio]  high  10year	|
|	39	|	3year	|	high	|	[Equity ratio]  high  3year	|
|	39	|	1year	|	high	|	[Equity ratio]  high  1year	|
|	39	|	last	|	latest	|	[Equity ratio]  latest	|
|	39	|	15year	|	low	|	[Equity ratio]  low  15year	|
|	39	|	5year	|	low	|	[Equity ratio]  low  5year	|
|	39	|	7year	|	low	|	[Equity ratio]  low  7year	|
|	39	|	10year	|	low	|	[Equity ratio]  low  10year	|
|	39	|	3year	|	low	|	[Equity ratio]  low  3year	|
|	39	|	1year	|	low	|	[Equity ratio]  low  1year	|
|	39	|	15year	|	mean	|	[Equity ratio]  mean  15year	|
|	39	|	5year	|	mean	|	[Equity ratio]  mean  5year	|
|	39	|	7year	|	mean	|	[Equity ratio]  mean  7year	|
|	39	|	10year	|	mean	|	[Equity ratio]  mean  10year	|
|	39	|	3year	|	mean	|	[Equity ratio]  mean  3year	|
|	39	|	1year	|	mean	|	[Equity ratio]  mean  1year	|
|	39	|	15year	|	cagr	|	[Equity ratio]  cagr  15year	|
|	39	|	5year	|	cagr	|	[Equity ratio]  cagr  5year	|
|	39	|	7year	|	cagr	|	[Equity ratio]  cagr  7year	|
|	39	|	10year	|	cagr	|	[Equity ratio]  cagr  10year	|
|	39	|	3year	|	cagr	|	[Equity ratio]  cagr  3year	|
|	39	|	1year	|	cagr	|	[Equity ratio]  cagr  1year	|
|	4	|	15year	|	high	|	[P/B]  high  15year	|
|	4	|	5year	|	high	|	[P/B]  high  5year	|
|	4	|	7year	|	high	|	[P/B]  high  7year	|
|	4	|	10year	|	high	|	[P/B]  high  10year	|
|	4	|	3year	|	high	|	[P/B]  high  3year	|
|	4	|	1year	|	high	|	[P/B]  high  1year	|
|	4	|	last	|	latest	|	[P/B]  latest	|
|	4	|	15year	|	low	|	[P/B]  low  15year	|
|	4	|	5year	|	low	|	[P/B]  low  5year	|
|	4	|	7year	|	low	|	[P/B]  low  7year	|
|	4	|	10year	|	low	|	[P/B]  low  10year	|
|	4	|	3year	|	low	|	[P/B]  low  3year	|
|	4	|	1year	|	low	|	[P/B]  low  1year	|
|	4	|	15year	|	mean	|	[P/B]  mean  15year	|
|	4	|	5year	|	mean	|	[P/B]  mean  5year	|
|	4	|	7year	|	mean	|	[P/B]  mean  7year	|
|	4	|	10year	|	mean	|	[P/B]  mean  10year	|
|	4	|	3year	|	mean	|	[P/B]  mean  3year	|
|	4	|	1year	|	mean	|	[P/B]  mean  1year	|
|	4	|	15year	|	cagr	|	[P/B]  cagr  15year	|
|	4	|	5year	|	cagr	|	[P/B]  cagr  5year	|
|	4	|	7year	|	cagr	|	[P/B]  cagr  7year	|
|	4	|	10year	|	cagr	|	[P/B]  cagr  10year	|
|	4	|	3year	|	cagr	|	[P/B]  cagr  3year	|
|	4	|	1year	|	cagr	|	[P/B]  cagr  1year	|
|	40	|	15year	|	high	|	[Debt to Equity]  high  15year	|
|	40	|	5year	|	high	|	[Debt to Equity]  high  5year	|
|	40	|	7year	|	high	|	[Debt to Equity]  high  7year	|
|	40	|	10year	|	high	|	[Debt to Equity]  high  10year	|
|	40	|	3year	|	high	|	[Debt to Equity]  high  3year	|
|	40	|	1year	|	high	|	[Debt to Equity]  high  1year	|
|	40	|	last	|	latest	|	[Debt to Equity]  latest	|
|	40	|	15year	|	low	|	[Debt to Equity]  low  15year	|
|	40	|	5year	|	low	|	[Debt to Equity]  low  5year	|
|	40	|	7year	|	low	|	[Debt to Equity]  low  7year	|
|	40	|	10year	|	low	|	[Debt to Equity]  low  10year	|
|	40	|	3year	|	low	|	[Debt to Equity]  low  3year	|
|	40	|	1year	|	low	|	[Debt to Equity]  low  1year	|
|	40	|	15year	|	mean	|	[Debt to Equity]  mean  15year	|
|	40	|	5year	|	mean	|	[Debt to Equity]  mean  5year	|
|	40	|	7year	|	mean	|	[Debt to Equity]  mean  7year	|
|	40	|	10year	|	mean	|	[Debt to Equity]  mean  10year	|
|	40	|	3year	|	mean	|	[Debt to Equity]  mean  3year	|
|	40	|	1year	|	mean	|	[Debt to Equity]  mean  1year	|
|	40	|	15year	|	cagr	|	[Debt to Equity]  cagr  15year	|
|	40	|	5year	|	cagr	|	[Debt to Equity]  cagr  5year	|
|	40	|	7year	|	cagr	|	[Debt to Equity]  cagr  7year	|
|	40	|	10year	|	cagr	|	[Debt to Equity]  cagr  10year	|
|	40	|	3year	|	cagr	|	[Debt to Equity]  cagr  3year	|
|	40	|	1year	|	cagr	|	[Debt to Equity]  cagr  1year	|
|	41	|	15year	|	high	|	[Net Debt %]  high  15year	|
|	41	|	5year	|	high	|	[Net Debt %]  high  5year	|
|	41	|	7year	|	high	|	[Net Debt %]  high  7year	|
|	41	|	10year	|	high	|	[Net Debt %]  high  10year	|
|	41	|	3year	|	high	|	[Net Debt %]  high  3year	|
|	41	|	1year	|	high	|	[Net Debt %]  high  1year	|
|	41	|	last	|	latest	|	[Net Debt %]  latest	|
|	41	|	15year	|	low	|	[Net Debt %]  low  15year	|
|	41	|	5year	|	low	|	[Net Debt]  low  5year	|# Overview
Access the KPIs that is shown in the Börsdata Screener.
The KPI always return the lastest value based on last report and EndDay price.    
There is no history for Screener Kpis.

# Screener API Browser
In the screener at Borsdata you will see an "API URL" button inside the Kpi selection window.  
https://borsdata.se/en/screener  
![ScreenerApiWindow](https://borsdata.blob.core.windows.net/images/api/ScreenerApiWindow.jpg)   
The Url will show you the uniqe Api call for the selected KPI.

# Test API call
Stockprice performance (%) for last 6 month.   
https://apiservice.borsdata.se/v1/instruments/kpis/151/6month/return?authKey=[YOUR_API_KEY]    


## Screener API Browser - "URL is not Found"
Some Kpis in screener will Show "URL is not Found".   
This KPI is shown in the screener but is not a available from Screener API.  
The data is available on the instrument, stockprice or Report data.  

# Return data
You will get a datalist of values. 

| Value | Desc | 
| :---         |     :---    |  
| i   | Instrument Id| 
| n     | Number       | 
| s | string       | 

Some Kpis return numbers and some Kpis return strings.  
There is Kpis that give both.  
Its up to you to select the correct value based on what Kpi you asking for.

Screener KPI call is following  
/v1/instruments/{insid}/kpis/{kpiId}/{calcGroup}/{calc}  


# Kpi Screener List

|	KpiId	|   calcGroup |	Calc	|	Description	|
|  ---          | ----          | -----         | -----                 |  
|	1	|	15year	|	high	|	[Dividend Yield]  high  15year	|
|	1	|	5year	|	high	|	[Dividend Yield]  high  5year	|
|	1	|	7year	|	high	|	[Dividend Yield]  high  7year	|
|	1	|	10year	|	high	|	[Dividend Yield]  high  10year	|
|	1	|	3year	|	high	|	[Dividend Yield]  high  3year	|
|	1	|	1year	|	high	|	[Dividend Yield]  high  1year	|
|	1	|	last	|	latest	|	[Dividend Yield]  latest	|
|	1	|	15year	|	low	|	[Dividend Yield]  low  15year	|
|	1	|	5year	|	low	|	[Dividend Yield]  low  5year	|
|	1	|	7year	|	low	|	[Dividend Yield]  low  7year	|
|	1	|	10year	|	low	|	[Dividend Yield]  low  10year	|
|	1	|	3year	|	low	|	[Dividend Yield]  low  3year	|
|	1	|	1year	|	low	|	[Dividend Yield]  low  1year	|
|	1	|	15year	|	mean	|	[Dividend Yield]  mean  15year	|
|	1	|	5year	|	mean	|	[Dividend Yield]  mean  5year	|
|	1	|	7year	|	mean	|	[Dividend Yield]  mean  7year	|
|	1	|	10year	|	mean	|	[Dividend Yield]  mean  10year	|
|	1	|	3year	|	mean	|	[Dividend Yield]  mean  3year	|
|	1	|	1year	|	mean	|	[Dividend Yield]  mean  1year	|
|	1	|	15year	|	sum	|	[Dividend Yield]  sum  15year	|
|	1	|	5year	|	sum	|	[Dividend Yield]  sum  5year	|
|	1	|	7year	|	sum	|	[Dividend Yield]  sum  7year	|
|	1	|	10year	|	sum	|	[Dividend Yield]  sum  10year	|
|	1	|	3year	|	sum	|	[Dividend Yield]  sum  3year	|
|	1	|	1year	|	sum	|	[Dividend Yield]  sum  1year	|
|	1	|	15year	|	cagr	|	[Dividend Yield]  cagr  15year	|
|	1	|	5year	|	cagr	|	[Dividend Yield]  cagr  5year	|
|	1	|	7year	|	cagr	|	[Dividend Yield]  cagr  7year	|
|	1	|	10year	|	cagr	|	[Dividend Yield]  cagr  10year	|
|	1	|	3year	|	cagr	|	[Dividend Yield]  cagr  3year	|
|	1	|	1year	|	cagr	|	[Dividend Yield]  cagr  1year	|
|	10	|	15year	|	high	|	[EV/EBIT]  high  15year	|
|	10	|	5year	|	high	|	[EV/EBIT]  high  5year	|
|	10	|	7year	|	high	|	[EV/EBIT]  high  7year	|
|	10	|	10year	|	high	|	[EV/EBIT]  high  10year	|
|	10	|	3year	|	high	|	[EV/EBIT]  high  3year	|
|	10	|	1year	|	high	|	[EV/EBIT]  high  1year	|
|	10	|	last	|	latest	|	[EV/EBIT]  latest	|
|	10	|	15year	|	low	|	[EV/EBIT]  low  15year	|
|	10	|	5year	|	low	|	[EV/EBIT]  low  5year	|
|	10	|	7year	|	low	|	[EV/EBIT]  low  7year	|
|	10	|	10year	|	low	|	[EV/EBIT]  low  10year	|
|	10	|	3year	|	low	|	[EV/EBIT]  low  3year	|
|	10	|	1year	|	low	|	[EV/EBIT]  low  1year	|
|	10	|	15year	|	mean	|	[EV/EBIT]  mean  15year	|
|	10	|	5year	|	mean	|	[EV/EBIT]  mean  5year	|
|	10	|	7year	|	mean	|	[EV/EBIT]  mean  7year	|
|	10	|	10year	|	mean	|	[EV/EBIT]  mean  10year	|
|	10	|	3year	|	mean	|	[EV/EBIT]  mean  3year	|
|	10	|	1year	|	mean	|	[EV/EBIT]  mean  1year	|
|	10	|	15year	|	cagr	|	[EV/EBIT]  cagr  15year	|
|	10	|	5year	|	cagr	|	[EV/EBIT]  cagr  5year	|
|	10	|	7year	|	cagr	|	[EV/EBIT]  cagr  7year	|
|	10	|	10year	|	cagr	|	[EV/EBIT]  cagr  10year	|
|	10	|	3year	|	cagr	|	[EV/EBIT]  cagr  3year	|
|	10	|	1year	|	cagr	|	[EV/EBIT]  cagr  1year	|
|	100	|	15year	|	high	|	[Assets growth]  high  15year	|
|	100	|	5year	|	high	|	[Assets growth]  high  5year	|
|	100	|	7year	|	high	|	[Assets growth]  high  7year	|
|	100	|	10year	|	high	|	[Assets growth]  high  10year	|
|	100	|	3year	|	high	|	[Assets growth]  high  3year	|
|	100	|	1year	|	high	|	[Assets growth]  high  1year	|
|	100	|	15year	|	low	|	[Assets growth]  low  15year	|
|	100	|	5year	|	low	|	[Assets growth]  low  5year	|
|	100	|	7year	|	low	|	[Assets growth]  low  7year	|
|	100	|	10year	|	low	|	[Assets growth]  low  10year	|
|	100	|	3year	|	low	|	[Assets growth]  low  3year	|
|	100	|	1year	|	low	|	[Assets growth]  low  1year	|
|	100	|	last	|	latest	|	[Assets growth]  latest	|
|	100	|	15year	|	mean	|	[Assets growth]  mean  15year	|
|	100	|	5year	|	mean	|	[Assets growth]  mean  5year	|
|	100	|	7year	|	mean	|	[Assets growth]  mean  7year	|
|	100	|	10year	|	mean	|	[Assets growth]  mean  10year	|
|	100	|	3year	|	mean	|	[Assets growth]  mean  3year	|
|	100	|	1year	|	mean	|	[Assets growth]  mean  1year	|
|	100	|	15year	|	cagr	|	[Assets growth]  cagr  15year	|
|	100	|	5year	|	cagr	|	[Assets growth]  cagr  5year	|
|	100	|	7year	|	cagr	|	[Assets growth]  cagr  7year	|
|	100	|	10year	|	cagr	|	[Assets growth]  cagr  10year	|
|	100	|	3year	|	cagr	|	[Assets growth]  cagr  3year	|
|	100	|	1year	|	cagr	|	[Assets growth]  cagr  1year	|
|	11	|	15year	|	high	|	[EV/EBITDA]  high  15year	|
|	11	|	5year	|	high	|	[EV/EBITDA]  high  5year	|
|	11	|	7year	|	high	|	[EV/EBITDA]  high  7year	|
|	11	|	10year	|	high	|	[EV/EBITDA]  high  10year	|
|	11	|	3year	|	high	|	[EV/EBITDA]  high  3year	|
|	11	|	1year	|	high	|	[EV/EBITDA]  high  1year	|
|	11	|	last	|	latest	|	[EV/EBITDA]  latest	|
|	11	|	15year	|	low	|	[EV/EBITDA]  low  15year	|
|	11	|	5year	|	low	|	[EV/EBITDA]  low  5year	|
|	11	|	7year	|	low	|	[EV/EBITDA]  low  7year	|
|	11	|	10year	|	low	|	[EV/EBITDA]  low  10year	|
|	11	|	3year	|	low	|	[EV/EBITDA]  low  3year	|
|	11	|	1year	|	low	|	[EV/EBITDA]  low  1year	|
|	11	|	15year	|	mean	|	[EV/EBITDA]  mean  15year	|
|	11	|	5year	|	mean	|	[EV/EBITDA]  mean  5year	|
|	11	|	7year	|	mean	|	[EV/EBITDA]  mean  7year	|
|	11	|	10year	|	mean	|	[EV/EBITDA]  mean  10year	|
|	11	|	3year	|	mean	|	[EV/EBITDA]  mean  3year	|
|	11	|	1year	|	mean	|	[EV/EBITDA]  mean  1year	|
|	11	|	15year	|	cagr	|	[EV/EBITDA]  cagr  15year	|
|	11	|	5year	|	cagr	|	[EV/EBITDA]  cagr  5year	|
|	11	|	7year	|	cagr	|	[EV/EBITDA]  cagr  7year	|
|	11	|	10year	|	cagr	|	[EV/EBITDA]  cagr  10year	|
|	11	|	3year	|	cagr	|	[EV/EBITDA]  cagr  3year	|
|	11	|	1year	|	cagr	|	[EV/EBITDA]  cagr  1year	|
|	12	|	15year	|	high	|	[EV/E]  high  15year	|
|	12	|	5year	|	high	|	[EV/E]  high  5year	|
|	12	|	7year	|	high	|	[EV/E]  high  7year	|
|	12	|	10year	|	high	|	[EV/E]  high  10year	|
|	12	|	3year	|	high	|	[EV/E]  high  3year	|
|	12	|	1year	|	high	|	[EV/E]  high  1year	|
|	12	|	last	|	latest	|	[EV/E]  latest	|
|	12	|	15year	|	low	|	[EV/E]  low  15year	|
|	12	|	5year	|	low	|	[EV/E]  low  5year	|
|	12	|	7year	|	low	|	[EV/E]  low  7year	|
|	12	|	10year	|	low	|	[EV/E]  low  10year	|
|	12	|	3year	|	low	|	[EV/E]  low  3year	|
|	12	|	1year	|	low	|	[EV/E]  low  1year	|
|	12	|	15year	|	mean	|	[EV/E]  mean  15year	|
|	12	|	5year	|	mean	|	[EV/E]  mean  5year	|
|	12	|	7year	|	mean	|	[EV/E]  mean  7year	|
|	12	|	10year	|	mean	|	[EV/E]  mean  10year	|
|	12	|	3year	|	mean	|	[EV/E]  mean  3year	|
|	12	|	1year	|	mean	|	[EV/E]  mean  1year	|
|	12	|	15year	|	cagr	|	[EV/E]  cagr  15year	|
|	12	|	5year	|	cagr	|	[EV/E]  cagr  5year	|
|	12	|	7year	|	cagr	|	[EV/E]  cagr  7year	|
|	12	|	10year	|	cagr	|	[EV/E]  cagr  10year	|
|	12	|	3year	|	cagr	|	[EV/E]  cagr  3year	|
|	12	|	1year	|	cagr	|	[EV/E]  cagr  1year	|
|	125	|	15year	|	high	|	[Profit  before tax]  high  15year	|
|	125	|	5year	|	high	|	[Profit  before tax]  high  5year	|
|	125	|	7year	|	high	|	[Profit  before tax]  high  7year	|
|	125	|	10year	|	high	|	[Profit  before tax]  high  10year	|
|	125	|	3year	|	high	|	[Profit  before tax]  high  3year	|
|	125	|	1year	|	high	|	[Profit  before tax]  high  1year	|
|	125	|	15year	|	low	|	[Profit  before tax]  low  15year	|
|	125	|	5year	|	low	|	[Profit  before tax]  low  5year	|
|	125	|	7year	|	low	|	[Profit  before tax]  low  7year	|
|	125	|	10year	|	low	|	[Profit  before tax]  low  10year	|
|	125	|	3year	|	low	|	[Profit  before tax]  low  3year	|
|	125	|	1year	|	low	|	[Profit  before tax]  low  1year	|
|	125	|	last	|	latest	|	[Profit  before tax] latest	|
|	125	|	15year	|	mean	|	[Profit  before tax]  mean  15year	|
|	125	|	5year	|	mean	|	[Profit  before tax]  mean  5year	|
|	125	|	7year	|	mean	|	[Profit  before tax]  mean  7year	|
|	125	|	10year	|	mean	|	[Profit  before tax]  mean  10year	|
|	125	|	3year	|	mean	|	[Profit  before tax]  mean  3year	|
|	125	|	1year	|	mean	|	[Profit  before tax]  mean  1year	|
|	125	|	15year	|	sum	|	[Profit  before tax]  sum  15year	|
|	125	|	5year	|	sum	|	[Profit  before tax]  sum  5year	|
|	125	|	7year	|	sum	|	[Profit  before tax]  sum  7year	|
|	125	|	10year	|	sum	|	[Profit  before tax]  sum  10year	|
|	125	|	3year	|	sum	|	[Profit  before tax]  sum  3year	|
|	125	|	1year	|	sum	|	[Profit  before tax]  sum  1year	|
|	125	|	15year	|	cagr	|	[Profit  before tax]  cagr  15year	|
|	125	|	5year	|	cagr	|	[Profit  before tax]  cagr  5year	|
|	125	|	7year	|	cagr	|	[Profit  before tax]  cagr  7year	|
|	125	|	10year	|	cagr	|	[Profit  before tax]  cagr  10year	|
|	125	|	3year	|	cagr	|	[Profit  before tax]  cagr  3year	|
|	125	|	1year	|	cagr	|	[Profit  before tax]  cagr  1year	|
|	125	|	last	|	psh	|	[Profit  before tax]  psh	|
|	126	|	15year	|	high	|	[Intangible assets]  high  15year	|
|	126	|	5year	|	high	|	[Intangible assets]  high  5year	|
|	126	|	7year	|	high	|	[Intangible assets]  high  7year	|
|	126	|	10year	|	high	|	[Intangible assets]  high  10year	|
|	126	|	3year	|	high	|	[Intangible assets]  high  3year	|
|	126	|	1year	|	high	|	[Intangible assets]  high  1year	|
|	126	|	15year	|	low	|	[Intangible assets]  low  15year	|
|	126	|	5year	|	low	|	[Intangible assets]  low  5year	|
|	126	|	7year	|	low	|	[Intangible assets]  low  7year	|
|	126	|	10year	|	low	|	[Intangible assets]  low  10year	|
|	126	|	3year	|	low	|	[Intangible assets]  low  3year	|
|	126	|	1year	|	low	|	[Intangible assets]  low  1year	|
|	126	|	last	|	latest	|	[Intangible assets] latest	|
|	126	|	15year	|	mean	|	[Intangible assets]  mean  15year	|
|	126	|	5year	|	mean	|	[Intangible assets]  mean  5year	|
|	126	|	7year	|	mean	|	[Intangible assets]  mean  7year	|
|	126	|	10year	|	mean	|	[Intangible assets]  mean  10year	|
|	126	|	3year	|	mean	|	[Intangible assets]  mean  3year	|
|	126	|	1year	|	mean	|	[Intangible assets]  mean  1year	|
|	126	|	15year	|	sum	|	[Intangible assets]  sum  15year	|
|	126	|	5year	|	sum	|	[Intangible assets]  sum  5year	|
|	126	|	7year	|	sum	|	[Intangible assets]  sum  7year	|
|	126	|	10year	|	sum	|	[Intangible assets]  sum  10year	|
|	126	|	3year	|	sum	|	[Intangible assets]  sum  3year	|
|	126	|	1year	|	sum	|	[Intangible assets]  sum  1year	|
|	126	|	15year	|	cagr	|	[Intangible assets]  cagr  15year	|
|	126	|	5year	|	cagr	|	[Intangible assets]  cagr  5year	|
|	126	|	7year	|	cagr	|	[Intangible assets]  cagr  7year	|
|	126	|	10year	|	cagr	|	[Intangible assets]  cagr  10year	|
|	126	|	3year	|	cagr	|	[Intangible assets]  cagr  3year	|
|	126	|	1year	|	cagr	|	[Intangible assets]  cagr  1year	|
|	126	|	last	|	psh	|	[Intangible assets]  psh	|
|	127	|	15year	|	high	|	[Tangible assets]  high  15year	|
|	127	|	5year	|	high	|	[Tangible assets]  high  5year	|
|	127	|	7year	|	high	|	[Tangible assets]  high  7year	|
|	127	|	10year	|	high	|	[Tangible assets]  high  10year	|
|	127	|	3year	|	high	|	[Tangible assets]  high  3year	|
|	127	|	1year	|	high	|	[Tangible assets]  high  1year	|
|	127	|	15year	|	low	|	[Tangible assets]  low  15year	|
|	127	|	5year	|	low	|	[Tangible assets]  low  5year	|
|	127	|	7year	|	low	|	[Tangible assets]  low  7year	|
|	127	|	10year	|	low	|	[Tangible assets]  low  10year	|
|	127	|	3year	|	low	|	[Tangible assets]  low  3year	|
|	127	|	1year	|	low	|	[Tangible assets]  low  1year	|
|	127	|	last	|	latest	|	[Tangible assets]  latest	|
|	127	|	15year	|	mean	|	[Tangible assets]  mean  15year	|
|	127	|	5year	|	mean	|	[Tangible assets]  mean  5year	|
|	127	|	7year	|	mean	|	[Tangible assets]  mean  7year	|
|	127	|	10year	|	mean	|	[Tangible assets]  mean  10year	|
|	127	|	3year	|	mean	|	[Tangible assets]  mean  3year	|
|	127	|	1year	|	mean	|	[Tangible assets]  mean  1year	|
|	127	|	15year	|	sum	|	[Tangible assets]  sum  15year	|
|	127	|	5year	|	sum	|	[Tangible assets]  sum  5year	|
|	127	|	7year	|	sum	|	[Tangible assets]  sum  7year	|
|	127	|	10year	|	sum	|	[Tangible assets]  sum  10year	|
|	127	|	3year	|	sum	|	[Tangible assets]  sum  3year	|
|	127	|	1year	|	sum	|	[Tangible assets]  sum  1year	|
|	127	|	15year	|	cagr	|	[Tangible assets]  cagr  15year	|
|	127	|	5year	|	cagr	|	[Tangible assets]  cagr  5year	|
|	127	|	7year	|	cagr	|	[Tangible assets]  cagr  7year	|
|	127	|	10year	|	cagr	|	[Tangible assets]  cagr  10year	|
|	127	|	3year	|	cagr	|	[Tangible assets]  cagr  3year	|
|	127	|	1year	|	cagr	|	[Tangible assets]  cagr  1year	|
|	127	|	last	|	psh	|	[Tangible assets]  psh	|
|	129	|	15year	|	high	|	[Non-current assets]  high  15year	|
|	129	|	5year	|	high	|	[Non-current assets]  high  5year	|
|	129	|	7year	|	high	|	[Non-current assets]  high  7year	|
|	129	|	10year	|	high	|	[Non-current assets]  high  10year	|
|	129	|	3year	|	high	|	[Non-current assets]  high  3year	|
|	129	|	1year	|	high	|	[Non-current assets]  high  1year	|
|	129	|	15year	|	low	|	[Non-current assets]  low  15year	|
|	129	|	5year	|	low	|	[Non-current assets]  low  5year	|
|	129	|	7year	|	low	|	[Non-current assets]  low  7year	|
|	129	|	10year	|	low	|	[Non-current assets]  low  10year	|
|	129	|	3year	|	low	|	[Non-current assets]  low  3year	|
|	129	|	1year	|	low	|	[Non-current assets]  low  1year	|
|	129	|	last	|	latest	|	[Non-current assets]  latest	|
|	129	|	15year	|	mean	|	[Non-current assets]  mean  15year	|
|	129	|	5year	|	mean	|	[Non-current assets]  mean  5year	|
|	129	|	7year	|	mean	|	[Non-current assets]  mean  7year	|
|	129	|	10year	|	mean	|	[Non-current assets]  mean  10year	|
|	129	|	3year	|	mean	|	[Non-current assets]  mean  3year	|
|	129	|	1year	|	mean	|	[Non-current assets]  mean  1year	|
|	129	|	15year	|	sum	|	[Non-current assets]  sum  15year	|
|	129	|	5year	|	sum	|	[Non-current assets]  sum  5year	|
|	129	|	7year	|	sum	|	[Non-current assets]  sum  7year	|
|	129	|	10year	|	sum	|	[Non-current assets]  sum  10year	|
|	129	|	3year	|	sum	|	[Non-current assets]  sum  3year	|
|	129	|	1year	|	sum	|	[Non-current assets]  sum  1year	|
|	129	|	15year	|	cagr	|	[Non-current assets]  cagr  15year	|
|	129	|	5year	|	cagr	|	[Non-current assets]  cagr  5year	|
|	129	|	7year	|	cagr	|	[Non-current assets]  cagr  7year	|
|	129	|	10year	|	cagr	|	[Non-current assets]  cagr  10year	|
|	129	|	3year	|	cagr	|	[Non-current assets]  cagr  3year	|
|	129	|	1year	|	cagr	|	[Non-current assets]  cagr  1year	|
|	129	|	last	|	psh	|	[Non-current assets]  psh	|
|	13	|	15year	|	high	|	[EV/FCF]  high  15year	|
|	13	|	5year	|	high	|	[EV/FCF]  high  5year	|
|	13	|	7year	|	high	|	[EV/FCF]  high  7year	|
|	13	|	10year	|	high	|	[EV/FCF]  high  10year	|
|	13	|	3year	|	high	|	[EV/FCF]  high  3year	|
|	13	|	1year	|	high	|	[EV/FCF]  high  1year	|
|	13	|	last	|	latest	|	[EV/FCF]  latest	|
|	13	|	15year	|	low	|	[EV/FCF]  low  15year	|
|	13	|	5year	|	low	|	[EV/FCF]  low  5year	|
|	13	|	7year	|	low	|	[EV/FCF]  low  7year	|
|	13	|	10year	|	low	|	[EV/FCF]  low  10year	|
|	13	|	3year	|	low	|	[EV/FCF]  low  3year	|
|	13	|	1year	|	low	|	[EV/FCF]  low  1year	|
|	13	|	15year	|	mean	|	[EV/FCF]  mean  15year	|
|	13	|	5year	|	mean	|	[EV/FCF]  mean  5year	|
|	13	|	7year	|	mean	|	[EV/FCF]  mean  7year	|
|	13	|	10year	|	mean	|	[EV/FCF]  mean  10year	|
|	13	|	3year	|	mean	|	[EV/FCF]  mean  3year	|
|	13	|	1year	|	mean	|	[EV/FCF]  mean  1year	|
|	13	|	15year	|	cagr	|	[EV/FCF]  cagr  15year	|
|	13	|	5year	|	cagr	|	[EV/FCF]  cagr  5year	|
|	13	|	7year	|	cagr	|	[EV/FCF]  cagr  7year	|
|	13	|	10year	|	cagr	|	[EV/FCF]  cagr  10year	|
|	13	|	3year	|	cagr	|	[EV/FCF]  cagr  3year	|
|	13	|	1year	|	cagr	|	[EV/FCF]  cagr  1year	|
|	130	|	15year	|	high	|	[Cash]  high  15year	|
|	130	|	5year	|	high	|	[Cash]  high  5year	|
|	130	|	7year	|	high	|	[Cash]  high  7year	|
|	130	|	10year	|	high	|	[Cash]  high  10year	|
|	130	|	3year	|	high	|	[Cash]  high  3year	|
|	130	|	1year	|	high	|	[Cash]  high  1year	|
|	130	|	15year	|	low	|	[Cash]  low  15year	|
|	130	|	5year	|	low	|	[Cash]  low  5year	|
|	130	|	7year	|	low	|	[Cash]  low  7year	|
|	130	|	10year	|	low	|	[Cash]  low  10year	|
|	130	|	3year	|	low	|	[Cash]  low  3year	|
|	130	|	1year	|	low	|	[Cash]  low  1year	|
|	130	|	last	|	latest	|	[Cash]  latest	|
|	130	|	15year	|	mean	|	[Cash]  mean  15year	|
|	130	|	5year	|	mean	|	[Cash]  mean  5year	|
|	130	|	7year	|	mean	|	[Cash]  mean  7year	|
|	130	|	10year	|	mean	|	[Cash]  mean  10year	|
|	130	|	3year	|	mean	|	[Cash]  mean  3year	|
|	130	|	1year	|	mean	|	[Cash]  mean  1year	|
|	130	|	15year	|	sum	|	[Cash]  sum  15year	|
|	130	|	5year	|	sum	|	[Cash]  sum  5year	|
|	130	|	7year	|	sum	|	[Cash]  sum  7year	|
|	130	|	10year	|	sum	|	[Cash]  sum  10year	|
|	130	|	3year	|	sum	|	[Cash]  sum  3year	|
|	130	|	1year	|	sum	|	[Cash]  sum  1year	|
|	130	|	15year	|	cagr	|	[Cash]  cagr  15year	|
|	130	|	5year	|	cagr	|	[Cash]  cagr  5year	|
|	130	|	7year	|	cagr	|	[Cash]  cagr  7year	|
|	130	|	10year	|	cagr	|	[Cash]  cagr  10year	|
|	130	|	3year	|	cagr	|	[Cash]  cagr  3year	|
|	130	|	1year	|	cagr	|	[Cash]  cagr  1year	|
|	130	|	last	|	psh	|	[Cash]  psh	|
|	131	|	15year	|	high	|	[Current assets]  high  15year	|
|	131	|	5year	|	high	|	[Current assets]  high  5year	|
|	131	|	7year	|	high	|	[Current assets]  high  7year	|
|	131	|	10year	|	high	|	[Current assets]  high  10year	|
|	131	|	3year	|	high	|	[Current assets]  high  3year	|
|	131	|	1year	|	high	|	[Current assets]  high  1year	|
|	131	|	15year	|	low	|	[Current assets]  low  15year	|
|	131	|	5year	|	low	|	[Current assets]  low  5year	|
|	131	|	7year	|	low	|	[Current assets]  low  7year	|
|	131	|	10year	|	low	|	[Current assets]  low  10year	|
|	131	|	3year	|	low	|	[Current assets]  low  3year	|
|	131	|	1year	|	low	|	[Current assets]  low  1year	|
|	131	|	last	|	latest	|	[Current assets]  latest	|
|	131	|	15year	|	mean	|	[Current assets]  mean  15year	|
|	131	|	5year	|	mean	|	[Current assets]  mean  5year	|
|	131	|	7year	|	mean	|	[Current assets]  mean  7year	|
|	131	|	10year	|	mean	|	[Current assets]  mean  10year	|
|	131	|	3year	|	mean	|	[Current assets]  mean  3year	|
|	131	|	1year	|	mean	|	[Current assets]  mean  1year	|
|	131	|	15year	|	sum	|	[Current assets]  sum  15year	|
|	131	|	5year	|	sum	|	[Current assets]  sum  5year	|
|	131	|	7year	|	sum	|	[Current assets]  sum  7year	|
|	131	|	10year	|	sum	|	[Current assets]  sum  10year	|
|	131	|	3year	|	sum	|	[Current assets]  sum  3year	|
|	131	|	1year	|	sum	|	[Current assets]  sum  1year	|
|	131	|	15year	|	cagr	|	[Current assets]  cagr  15year	|
|	131	|	5year	|	cagr	|	[Current assets]  cagr  5year	|
|	131	|	7year	|	cagr	|	[Current assets]  cagr  7year	|
|	131	|	10year	|	cagr	|	[Current assets]  cagr  10year	|
|	131	|	3year	|	cagr	|	[Current assets]  cagr  3year	|
|	131	|	1year	|	cagr	|	[Current assets]  cagr  1year	|
|	131	|	last	|	psh	|	[Current assets]  psh	|
|	132	|	15year	|	high	|	[Non-current liabilities]  high  15year	|
|	132	|	5year	|	high	|	[Non-current liabilities]  high  5year	|
|	132	|	7year	|	high	|	[Non-current liabilities]  high  7year	|
|	132	|	10year	|	high	|	[Non-current liabilities]  high  10year	|
|	132	|	3year	|	high	|	[Non-current liabilities]  high  3year	|
|	132	|	1year	|	high	|	[Non-current liabilities]  high  1year	|
|	132	|	15year	|	low	|	[Non-current liabilities]  low  15year	|
|	132	|	5year	|	low	|	[Non-current liabilities]  low  5year	|
|	132	|	7year	|	low	|	[Non-current liabilities]  low  7year	|
|	132	|	10year	|	low	|	[Non-current liabilities]  low  10year	|
|	132	|	3year	|	low	|	[Non-current liabilities]  low  3year	|
|	132	|	1year	|	low	|	[Non-current liabilities]  low  1year	|
|	132	|	last	|	latest	|	[Non-current liabilities]  latest	|
|	132	|	15year	|	mean	|	[Non-current liabilities]  mean  15year	|
|	132	|	5year	|	mean	|	[Non-current liabilities]  mean  5year	|
|	132	|	7year	|	mean	|	[Non-current liabilities]  mean  7year	|
|	132	|	10year	|	mean	|	[Non-current liabilities]  mean  10year	|
|	132	|	3year	|	mean	|	[Non-current liabilities]  mean  3year	|
|	132	|	1year	|	mean	|	[Non-current liabilities]  mean  1year	|
|	132	|	15year	|	sum	|	[Non-current liabilities]  sum  15year	|
|	132	|	5year	|	sum	|	[Non-current liabilities]  sum  5year	|
|	132	|	7year	|	sum	|	[Non-current liabilities]  sum  7year	|
|	132	|	10year	|	sum	|	[Non-current liabilities]  sum  10year	|
|	132	|	3year	|	sum	|	[Non-current liabilities]  sum  3year	|
|	132	|	1year	|	sum	|	[Non-current liabilities]  sum  1year	|
|	132	|	15year	|	cagr	|	[Non-current liabilities]  cagr  15year	|
|	132	|	5year	|	cagr	|	[Non-current liabilities]  cagr  5year	|
|	132	|	7year	|	cagr	|	[Non-current liabilities]  cagr  7year	|
|	132	|	10year	|	cagr	|	[Non-current liabilities]  cagr  10year	|
|	132	|	3year	|	cagr	|	[Non-current liabilities]  cagr  3year	|
|	132	|	1year	|	cagr	|	[Non-current liabilities]  cagr  1year	|
|	132	|	last	|	psh	|	[Non-current liabilities]  psh	|
|	133	|	15year	|	high	|	[Current liabilities]  high  15year	|
|	133	|	5year	|	high	|	[Current liabilities]  high  5year	|
|	133	|	7year	|	high	|	[Current liabilities]  high  7year	|
|	133	|	10year	|	high	|	[Current liabilities]  high  10year	|
|	133	|	3year	|	high	|	[Current liabilities]  high  3year	|
|	133	|	1year	|	high	|	[Current liabilities]  high  1year	|
|	133	|	15year	|	low	|	[Current liabilities]  low  15year	|
|	133	|	5year	|	low	|	[Current liabilities]  low  5year	|
|	133	|	7year	|	low	|	[Current liabilities]  low  7year	|
|	133	|	10year	|	low	|	[Current liabilities]  low  10year	|
|	133	|	3year	|	low	|	[Current liabilities]  low  3year	|
|	133	|	1year	|	low	|	[Current liabilities]  low  1year	|
|	133	|	last	|	latest	|	[Current liabilities]  latest	|
|	133	|	15year	|	mean	|	[Current liabilities]  mean  15year	|
|	133	|	5year	|	mean	|	[Current liabilities]  mean  5year	|
|	133	|	7year	|	mean	|	[Current liabilities]  mean  7year	|
|	133	|	10year	|	mean	|	[Current liabilities]  mean  10year	|
|	133	|	3year	|	mean	|	[Current liabilities]  mean  3year	|
|	133	|	1year	|	mean	|	[Current liabilities]  mean  1year	|
|	133	|	15year	|	sum	|	[Current liabilities]  sum  15year	|
|	133	|	5year	|	sum	|	[Current liabilities]  sum  5year	|
|	133	|	7year	|	sum	|	[Current liabilities]  sum  7year	|
|	133	|	10year	|	sum	|	[Current liabilities]  sum  10year	|
|	133	|	3year	|	sum	|	[Current liabilities]  sum  3year	|
|	133	|	1year	|	sum	|	[Current liabilities]  sum  1year	|
|	133	|	15year	|	cagr	|	[Current liabilities]  cagr  15year	|
|	133	|	5year	|	cagr	|	[Current liabilities]  cagr  5year	|
|	133	|	7year	|	cagr	|	[Current liabilities]  cagr  7year	|
|	133	|	10year	|	cagr	|	[Current liabilities]  cagr  10year	|
|	133	|	3year	|	cagr	|	[Current liabilities]  cagr  3year	|
|	133	|	1year	|	cagr	|	[Current liabilities]  cagr  1year	|
|	133	|	last	|	psh	|	[Current liabilities]  psh	|
|	134	|	15year	|	high	|	[Total Equity and Liabilities]  high  15year	|
|	134	|	5year	|	high	|	[Total Equity and Liabilities]  high  5year	|
|	134	|	7year	|	high	|	[Total Equity and Liabilities]  high  7year	|
|	134	|	10year	|	high	|	[Total Equity and Liabilities]  high  10year	|
|	134	|	3year	|	high	|	[Total Equity and Liabilities]  high  3year	|
|	134	|	1year	|	high	|	[Total Equity and Liabilities]  high  1year	|
|	134	|	15year	|	low	|	[Total Equity and Liabilities]  low  15year	|
|	134	|	5year	|	low	|	[Total Equity and Liabilities]  low  5year	|
|	134	|	7year	|	low	|	[Total Equity and Liabilities]  low  7year	|
|	134	|	10year	|	low	|	[Total Equity and Liabilities]  low  10year	|
|	134	|	3year	|	low	|	[Total Equity and Liabilities]  low  3year	|
|	134	|	1year	|	low	|	[Total Equity and Liabilities]  low  1year	|
|	134	|	last	|	latest	|	[Total Equity and Liabilities]  latest	|
|	134	|	15year	|	mean	|	[Total Equity and Liabilities]  mean  15year	|
|	134	|	5year	|	mean	|	[Total Equity and Liabilities]  mean  5year	|
|	134	|	7year	|	mean	|	[Total Equity and Liabilities]  mean  7year	|
|	134	|	10year	|	mean	|	[Total Equity and Liabilities]  mean  10year	|
|	134	|	3year	|	mean	|	[Total Equity and Liabilities]  mean  3year	|
|	134	|	1year	|	mean	|	[Total Equity and Liabilities]  mean  1year	|
|	134	|	15year	|	sum	|	[Total Equity and Liabilities]  sum  15year	|
|	134	|	5year	|	sum	|	[Total Equity and Liabilities]  sum  5year	|
|	134	|	7year	|	sum	|	[Total Equity and Liabilities]  sum  7year	|
|	134	|	10year	|	sum	|	[Total Equity and Liabilities]  sum  10year	|
|	134	|	3year	|	sum	|	[Total Equity and Liabilities]  sum  3year	|
|	134	|	1year	|	sum	|	[Total Equity and Liabilities]  sum  1year	|
|	134	|	15year	|	cagr	|	[Total Equity and Liabilities]  cagr  15year	|
|	134	|	5year	|	cagr	|	[Total Equity and Liabilities]  cagr  5year	|
|	134	|	7year	|	cagr	|	[Total Equity and Liabilities]  cagr  7year	|
|	134	|	10year	|	cagr	|	[Total Equity and Liabilities]  cagr  10year	|
|	134	|	3year	|	cagr	|	[Total Equity and Liabilities]  cagr  3year	|
|	134	|	1year	|	cagr	|	[Total Equity and Liabilities]  cagr  1year	|
|	134	|	last	|	psh	|	[Total Equity and Liabilities]  psh	|
|	135	|	15year	|	high	|	[Gross profit]  high  15year	|
|	135	|	5year	|	high	|	[Gross profit]  high  5year	|
|	135	|	7year	|	high	|	[Gross profit]  high  7year	|
|	135	|	10year	|	high	|	[Gross profit]  high  10year	|
|	135	|	3year	|	high	|	[Gross profit]  high  3year	|
|	135	|	1year	|	high	|	[Gross profit]  high  1year	|
|	135	|	15year	|	low	|	[Gross profit]  low  15year	|
|	135	|	5year	|	low	|	[Gross profit]  low  5year	|
|	135	|	7year	|	low	|	[Gross profit]  low  7year	|
|	135	|	10year	|	low	|	[Gross profit]  low  10year	|
|	135	|	3year	|	low	|	[Gross profit]  low  3year	|
|	135	|	1year	|	low	|	[Gross profit]  low  1year	|
|	135	|	last	|	latest	|	[Gross profit]  latest	|
|	135	|	15year	|	mean	|	[Gross profit]  mean  15year	|
|	135	|	5year	|	mean	|	[Gross profit]  mean  5year	|
|	135	|	7year	|	mean	|	[Gross profit]  mean  7year	|
|	135	|	10year	|	mean	|	[Gross profit]  mean  10year	|
|	135	|	3year	|	mean	|	[Gross profit]  mean  3year	|
|	135	|	1year	|	mean	|	[Gross profit]  mean  1year	|
|	135	|	15year	|	sum	|	[Gross profit]  sum  15year	|
|	135	|	5year	|	sum	|	[Gross profit]  sum  5year	|
|	135	|	7year	|	sum	|	[Gross profit]  sum  7year	|
|	135	|	10year	|	sum	|	[Gross profit]  sum  10year	|
|	135	|	3year	|	sum	|	[Gross profit]  sum  3year	|
|	135	|	1year	|	sum	|	[Gross profit]  sum  1year	|
|	135	|	15year	|	cagr	|	[Gross profit]  cagr  15year	|
|	135	|	5year	|	cagr	|	[Gross profit]  cagr  5year	|
|	135	|	7year	|	cagr	|	[Gross profit]  cagr  7year	|
|	135	|	10year	|	cagr	|	[Gross profit]  cagr  10year	|
|	135	|	3year	|	cagr	|	[Gross profit]  cagr  3year	|
|	135	|	1year	|	cagr	|	[Gross profit]  cagr  1year	|
|	135	|	last	|	psh	|	[Gross profit]  psh	|
|	137	|	15year	|	high	|	[Total liabilities]  high  15year	|
|	137	|	5year	|	high	|	[Total liabilities]  high  5year	|
|	137	|	7year	|	high	|	[Total liabilities]  high  7year	|
|	137	|	10year	|	high	|	[Total liabilities]  high  10year	|
|	137	|	3year	|	high	|	[Total liabilities]  high  3year	|
|	137	|	1year	|	high	|	[Total liabilities]  high  1year	|
|	137	|	15year	|	low	|	[Total liabilities]  low  15year	|
|	137	|	5year	|	low	|	[Total liabilities]  low  5year	|
|	137	|	7year	|	low	|	[Total liabilities]  low  7year	|
|	137	|	10year	|	low	|	[Total liabilities]  low  10year	|
|	137	|	3year	|	low	|	[Total liabilities]  low  3year	|
|	137	|	1year	|	low	|	[Total liabilities]  low  1year	|
|	137	|	last	|	latest	|	[Total liabilities]  latest	|
|	137	|	15year	|	mean	|	[Total liabilities]  mean  15year	|
|	137	|	5year	|	mean	|	[Total liabilities]  mean  5year	|
|	137	|	7year	|	mean	|	[Total liabilities]  mean  7year	|
|	137	|	10year	|	mean	|	[Total liabilities]  mean  10year	|
|	137	|	3year	|	mean	|	[Total liabilities]  mean  3year	|
|	137	|	1year	|	mean	|	[Total liabilities]  mean  1year	|
|	137	|	15year	|	sum	|	[Total liabilities]  sum  15year	|
|	137	|	5year	|	sum	|	[Total liabilities]  sum  5year	|
|	137	|	7year	|	sum	|	[Total liabilities]  sum  7year	|
|	137	|	10year	|	sum	|	[Total liabilities]  sum  10year	|
|	137	|	3year	|	sum	|	[Total liabilities]  sum  3year	|
|	137	|	1year	|	sum	|	[Total liabilities]  sum  1year	|
|	137	|	15year	|	cagr	|	[Total liabilities]  cagr  15year	|
|	137	|	5year	|	cagr	|	[Total liabilities]  cagr  5year	|
|	137	|	7year	|	cagr	|	[Total liabilities]  cagr  7year	|
|	137	|	10year	|	cagr	|	[Total liabilities]  cagr  10year	|
|	137	|	3year	|	cagr	|	[Total liabilities]  cagr  3year	|
|	137	|	1year	|	cagr	|	[Total liabilities]  cagr  1year	|
|	137	|	last	|	psh	|	[Total liabilities]  psh	|
|	138	|	15year	|	high	|	[Cash flow - Financing ]  high  15year	|
|	138	|	5year	|	high	|	[Cash flow - Financing ]  high  5year	|
|	138	|	7year	|	high	|	[Cash flow - Financing ]  high  7year	|
|	138	|	10year	|	high	|	[Cash flow - Financing ]  high  10year	|
|	138	|	3year	|	high	|	[Cash flow - Financing ]  high  3year	|
|	138	|	1year	|	high	|	[Cash flow - Financing ]  high  1year	|
|	138	|	15year	|	low	|	[Cash flow - Financing ]  low  15year	|
|	138	|	5year	|	low	|	[Cash flow - Financing ]  low  5year	|
|	138	|	7year	|	low	|	[Cash flow - Financing ]  low  7year	|
|	138	|	10year	|	low	|	[Cash flow - Financing ]  low  10year	|
|	138	|	3year	|	low	|	[Cash flow - Financing ]  low  3year	|
|	138	|	1year	|	low	|	[Cash flow - Financing ]  low  1year	|
|	138	|	last	|	latest	|	[Cash flow - Financing ]  latest	|
|	138	|	15year	|	mean	|	[Cash flow - Financing ]  mean  15year	|
|	138	|	5year	|	mean	|	[Cash flow - Financing ]  mean  5year	|
|	138	|	7year	|	mean	|	[Cash flow - Financing ]  mean  7year	|
|	138	|	10year	|	mean	|	[Cash flow - Financing ]  mean  10year	|
|	138	|	3year	|	mean	|	[Cash flow - Financing ]  mean  3year	|
|	138	|	1year	|	mean	|	[Cash flow - Financing ]  mean  1year	|
|	138	|	15year	|	sum	|	[Cash flow - Financing ]  sum  15year	|
|	138	|	5year	|	sum	|	[Cash flow - Financing ]  sum  5year	|
|	138	|	7year	|	sum	|	[Cash flow - Financing ]  sum  7year	|
|	138	|	10year	|	sum	|	[Cash flow - Financing ]  sum  10year	|
|	138	|	3year	|	sum	|	[Cash flow - Financing ]  sum  3year	|
|	138	|	1year	|	sum	|	[Cash flow - Financing ]  sum  1year	|
|	138	|	15year	|	cagr	|	[Cash flow - Financing ]  cagr  15year	|
|	138	|	5year	|	cagr	|	[Cash flow - Financing ]  cagr  5year	|
|	138	|	7year	|	cagr	|	[Cash flow - Financing ]  cagr  7year	|
|	138	|	10year	|	cagr	|	[Cash flow - Financing ]  cagr  10year	|
|	138	|	3year	|	cagr	|	[Cash flow - Financing ]  cagr  3year	|
|	138	|	1year	|	cagr	|	[Cash flow - Financing ]  cagr  1year	|
|	138	|	last	|	psh	|	[Cash flow - Financing ]  psh	|
|	148	|	15year	|	high	|	[Ordinary Dividend Yield]  high  15year	|
|	148	|	5year	|	high	|	[Ordinary Dividend Yield]  high  5year	|
|	148	|	7year	|	high	|	[Ordinary Dividend Yield]  high  7year	|
|	148	|	10year	|	high	|	[Ordinary Dividend Yield]  high  10year	|
|	148	|	3year	|	high	|	[Ordinary Dividend Yield]  high  3year	|
|	148	|	1year	|	high	|	[Ordinary Dividend Yield]  high  1year	|
|	148	|	last	|	latest	|	[Ordinary Dividend Yield]  latest	|
|	148	|	15year	|	low	|	[Ordinary Dividend Yield]  low  15year	|
|	148	|	5year	|	low	|	[Ordinary Dividend Yield]  low  5year	|
|	148	|	7year	|	low	|	[Ordinary Dividend Yield]  low  7year	|
|	148	|	10year	|	low	|	[Ordinary Dividend Yield]  low  10year	|
|	148	|	3year	|	low	|	[Ordinary Dividend Yield]  low  3year	|
|	148	|	1year	|	low	|	[Ordinary Dividend Yield]  low  1year	|
|	148	|	15year	|	mean	|	[Ordinary Dividend Yield]  mean  15year	|
|	148	|	5year	|	mean	|	[Ordinary Dividend Yield]  mean  5year	|
|	148	|	7year	|	mean	|	[Ordinary Dividend Yield]  mean  7year	|
|	148	|	10year	|	mean	|	[Ordinary Dividend Yield]  mean  10year	|
|	148	|	3year	|	mean	|	[Ordinary Dividend Yield]  mean  3year	|
|	148	|	1year	|	mean	|	[Ordinary Dividend Yield]  mean  1year	|
|	148	|	15year	|	sum	|	[Ordinary Dividend Yield]  sum  15year	|
|	148	|	5year	|	sum	|	[Ordinary Dividend Yield]  sum  5year	|
|	148	|	7year	|	sum	|	[Ordinary Dividend Yield]  sum  7year	|
|	148	|	10year	|	sum	|	[Ordinary Dividend Yield]  sum  10year	|
|	148	|	3year	|	sum	|	[Ordinary Dividend Yield]  sum  3year	|
|	148	|	1year	|	sum	|	[Ordinary Dividend Yield]  sum  1year	|
|	148	|	15year	|	cagr	|	[Ordinary Dividend Yield]  cagr  15year	|
|	148	|	5year	|	cagr	|	[Ordinary Dividend Yield]  cagr  5year	|
|	148	|	7year	|	cagr	|	[Ordinary Dividend Yield]  cagr  7year	|
|	148	|	10year	|	cagr	|	[Ordinary Dividend Yield]  cagr  10year	|
|	148	|	3year	|	cagr	|	[Ordinary Dividend Yield]  cagr  3year	|
|	148	|	1year	|	cagr	|	[Ordinary Dividend Yield]  cagr  1year	|
|	15	|	15year	|	high	|	[EV/S]  high  15year	|
|	15	|	5year	|	high	|	[EV/S]  high  5year	|
|	15	|	7year	|	high	|	[EV/S]  high  7year	|
|	15	|	10year	|	high	|	[EV/S]  high  10year	|
|	15	|	3year	|	high	|	[EV/S]  high  3year	|
|	15	|	1year	|	high	|	[EV/S]  high  1year	|
|	15	|	last	|	latest	|	[EV/S]  latest	|
|	15	|	15year	|	low	|	[EV/S]  low  15year	|
|	15	|	5year	|	low	|	[EV/S]  low  5year	|
|	15	|	7year	|	low	|	[EV/S]  low  7year	|
|	15	|	10year	|	low	|	[EV/S]  low  10year	|
|	15	|	3year	|	low	|	[EV/S]  low  3year	|
|	15	|	1year	|	low	|	[EV/S]  low  1year	|
|	15	|	15year	|	mean	|	[EV/S]  mean  15year	|
|	15	|	5year	|	mean	|	[EV/S]  mean  5year	|
|	15	|	7year	|	mean	|	[EV/S]  mean  7year	|
|	15	|	10year	|	mean	|	[EV/S]  mean  10year	|
|	15	|	3year	|	mean	|	[EV/S]  mean  3year	|
|	15	|	1year	|	mean	|	[EV/S]  mean  1year	|
|	15	|	15year	|	cagr	|	[EV/S]  cagr  15year	|
|	15	|	5year	|	cagr	|	[EV/S]  cagr  5year	|
|	15	|	7year	|	cagr	|	[EV/S]  cagr  7year	|
|	15	|	10year	|	cagr	|	[EV/S]  cagr  10year	|
|	15	|	3year	|	cagr	|	[EV/S]  cagr  3year	|
|	15	|	1year	|	cagr	|	[EV/S]  cagr  1year	|
|	151	|	last	|	default	|	[Stock price] lastest close	|
|	151	|	1day	|	return	|	[Stock price] Performance 1day	|
|	151	|	15year	|	return	|	[Stock price] Performance 15year	|
|	151	|	5year	|	return	|	[Stock price] Performance 5year	|
|	151	|	1month	|	return	|	[Stock price] Performance 1month	|
|	151	|	7year	|	return	|	[Stock price] Performance 7year	|
|	151	|	6month	|	return	|	[Stock price] Performance 6month	|
|	151	|	10year	|	return	|	[Stock price] Performance 10year	|
|	151	|	3month	|	return	|	[Stock price] Performance 3month	|
|	151	|	3year	|	return	|	[Stock price] Performance 3year	|
|	151	|	1week	|	return	|	[Stock price] Performance 1week	|
|	151	|	1year	|	return	|	[Stock price] Performance 1year	|
|	152	|	15year	|	default	|	[Stock price] Total return 15year	|
|	152	|	5year	|	default	|	[Stock price] Total return 5year	|
|	152	|	7year	|	default	|	[Stock price] Total return 7year	|
|	152	|	10year	|	default	|	[Stock price] Total return 10year	|
|	152	|	3year	|	default	|	[Stock price] Total return 3year	|
|	152	|	1year	|	default	|	[Stock price] Total return 1year	|
|	153	|	1day	|	default	|	[Latest Price / High-Low]    1day	|
|	153	|	5year	|	default	|	[Latest Price / High-Low]    5year	|
|	153	|	1month	|	default	|	[Latest Price / High-Low]    1month	|
|	153	|	6month	|	default	|	[Latest Price / High-Low]    6month	|
|	153	|	3month	|	default	|	[Latest Price / High-Low]    3month	|
|	153	|	3year	|	default	|	[Latest Price / High-Low]    3year	|
|	153	|	1week	|	default	|	[Latest Price / High-Low]    1week	|
|	153	|	1year	|	default	|	[Latest Price / High-Low]    1year	|
|	153	|	1day	|	high	|	[Stock price] lastest high	|
|	153	|	5year	|	high	|	[Stock price] high 5year	|
|	153	|	1month	|	high	|	[Stock price] high 1month	|
|	153	|	6month	|	high	|	[Stock price] high 6month	|
|	153	|	3month	|	high	|	[Stock price] high 3month	|
|	153	|	3year	|	high	|	[Stock price] high 3year	|
|	153	|	1week	|	high	|	[Stock price] high 1week	|
|	153	|	1year	|	high	|	[Stock price] high 1 year	|
|	153	|	1day	|	low	|	[Stock price] lastest low	|
|	153	|	5year	|	low	|	[Stock price] low 5 year	|
|	153	|	1month	|	low	|	[Stock price] low 1 month	|
|	153	|	6month	|	low	|	[Stock price] low 6month	|
|	153	|	3month	|	low	|	[Stock price] low 3 month	|
|	153	|	3year	|	low	|	[Stock price] low 3year	|
|	153	|	1week	|	low	|	[Stock price] low 1week	|
|	153	|	1year	|	low	|	[Stock price] low 1year	|
|	311	|	50day	|	default	|	[Volatility H-L %]    50day	|
|	311	|	100day	|	default	|	[Volatility H-L %]    100day	|
|	311	|	10day	|	default	|	[Volatility H-L %]    10day	|
|	311	|	30day	|	default	|	[Volatility H-L %]    30day	|
|	311	|	20day	|	default	|	[Volatility H-L %]    20day	|
|	312	|	50day	|	default	|	[Volatility Standard deviation]  50day	|
|	312	|	100day	|	default	|	[Volatility Standard deviation]  100day	|
|	312	|	10day	|	default	|	[Volatility Standard deviation]  10day	|
|	312	|	30day	|	default	|	[Volatility Standard deviation]  30day	|
|	312	|	20day	|	default	|	[Volatility Standard deviation]  20day	|
|	313	|	last	|	mean	|	[Volume] latest	|
|	313	|	50day	|	mean	|	[Volume]  mean  50day	|
|	313	|	5day	|	mean	|	[Volume]  mean  5day	|
|	313	|	100day	|	mean	|	[Volume]  mean  100day	|
|	313	|	10day	|	mean	|	[Volume]  mean  10day	|
|	313	|	20day	|	mean	|	[Volume]  mean  20day	|
|	314	|	50day	|	growth	|	[Volume] trend 50day	|
|	314	|	5day	|	growth	|	[Volume] trend 5day	|
|	314	|	100day	|	growth	|	[Volume] trend 100day	|
|	314	|	10day	|	growth	|	[Volume] trend 10day	|
|	314	|	20day	|	growth	|	[Volume] trend 20day	|
|	315	|	1day	|	diff	|	[Price Gap] down 1day	|
|	315	|	50day	|	diff	|	[Price Gap] down 50day	|
|	315	|	5day	|	diff	|	[Price Gap] down 5day	|
|	315	|	100day	|	diff	|	[Price Gap] down 100day	|
|	315	|	10day	|	diff	|	[Price Gap] down 10day	|
|	315	|	30day	|	diff	|	[Price Gap] down 30day	|
|	316	|	1day	|	diff	|	[Price Gap] up 1day	|
|	316	|	50day	|	diff	|	[Price Gap] up 50day	|
|	316	|	5day	|	diff	|	[Price Gap] up 5day	|
|	316	|	100day	|	diff	|	[Price Gap] up 100day	|
|	316	|	10day	|	diff	|	[Price Gap] up 10day	|
|	316	|	30day	|	diff	|	[Price Gap] up 30day	|
|	317	|	50day	|	mean	|	[Moving Average]  mean  50day	|
|	317	|	5day	|	mean	|	[Moving Average]  mean  5day	|
|	317	|	100day	|	mean	|	[Moving Average]  mean  100day	|
|	317	|	70day	|	mean	|	[Moving Average]  mean  70day	|
|	317	|	10day	|	mean	|	[Moving Average]  mean  10day	|
|	317	|	20day	|	mean	|	[Moving Average]  mean  20day	|
|	317	|	200day	|	mean	|	[Moving Average]  mean  200day	|
|	318	|	50day	|	diff	|	[Last Stock Price / MA]  diff  50day	|
|	318	|	5day	|	diff	|	[Last Stock Price / MA]  diff  5day	|
|	318	|	100day	|	diff	|	[Last Stock Price / MA]  diff  100day	|
|	318	|	70day	|	diff	|	[Last Stock Price / MA]  diff  70day	|
|	318	|	10day	|	diff	|	[Last Stock Price / MA]  diff  10day	|
|	318	|	20day	|	diff	|	[Last Stock Price / MA]  diff  20day	|
|	318	|	200day	|	diff	|	[Last Stock Price / MA]  diff  200day	|
|	158	|	ma20ma50	|	diff	|	[MA / MA]  diff  ma20ma50	|
|	158	|	ma20ma70	|	diff	|	[MA / MA]  diff  ma20ma70	|
|	158	|	ma50ma200	|	diff	|	[MA / MA]  diff  ma50ma200	|
|	158	|	ma5ma20	|	diff	|	[MA / MA]  diff  ma5ma20	|
|	159	|	last	|	default	|	[RSI] 14day	|
|	16	|	15year	|	high	|	[E/EV (%)]  high  15year	|
|	16	|	5year	|	high	|	[E/EV (%)]  high  5year	|
|	16	|	7year	|	high	|	[E/EV (%)]  high  7year	|
|	16	|	10year	|	high	|	[E/EV (%)]  high  10year	|
|	16	|	3year	|	high	|	[E/EV (%)]  high  3year	|
|	16	|	1year	|	high	|	[E/EV (%)]  high  1year	|
|	16	|	last	|	latest	|	[E/EV (%)]  latest	|
|	16	|	15year	|	low	|	[E/EV (%)]  low  15year	|
|	16	|	5year	|	low	|	[E/EV (%)]  low  5year	|
|	16	|	7year	|	low	|	[E/EV (%)]  low  7year	|
|	16	|	10year	|	low	|	[E/EV (%)]  low  10year	|
|	16	|	3year	|	low	|	[E/EV (%)]  low  3year	|
|	16	|	1year	|	low	|	[E/EV (%)]  low  1year	|
|	16	|	15year	|	mean	|	[E/EV (%)]  mean  15year	|
|	16	|	5year	|	mean	|	[E/EV (%)]  mean  5year	|
|	16	|	7year	|	mean	|	[E/EV (%)]  mean  7year	|
|	16	|	10year	|	mean	|	[E/EV (%)]  mean  10year	|
|	16	|	3year	|	mean	|	[E/EV (%)]  mean  3year	|
|	16	|	1year	|	mean	|	[E/EV (%)]  mean  1year	|
|	16	|	15year	|	cagr	|	[E/EV (%)]  cagr  15year	|
|	16	|	5year	|	cagr	|	[E/EV (%)]  cagr  5year	|
|	16	|	7year	|	cagr	|	[E/EV (%)]  cagr  7year	|
|	16	|	10year	|	cagr	|	[E/EV (%)]  cagr  10year	|
|	16	|	3year	|	cagr	|	[E/EV (%)]  cagr  3year	|
|	16	|	1year	|	cagr	|	[E/EV (%)]  cagr  1year	|
|	160	|	1day	|	trend	|	[RSI]  trend  1day	|
|	160	|	5day	|	trend	|	[RSI]  trend  5day	|
|	160	|	7day	|	trend	|	[RSI]  trend  7day	|
|	160	|	3day	|	trend	|	[RSI]  trend  3day	|
|	161	|	last	|	mean	|	[Bollinger band]  middle	|
|	161	|	last	|	diff	|	[Bollinger band]  distance	|
|	161	|	last	|	over	|	[Bollinger band]  over	|
|	161	|	last	|	under	|	[Bollinger band]  under	|
|	321	|	last	|	diff	|	[Bollinger band]  diff	|
|	322	|	last	|	diff	|	[Last Stock Price / BB]  diff	|
|	163	|	last	|	rank	|	[Magic Formula]  rank	|
|	164	|	last	|	point	|	[Graham Strategy]  point 	|
|	165	|	last	|	point	|	[Dividend strategy]  point	|
|	307	|	last	|	default	|	[Adj. NCAV / share]	|
|	308	|	last	|	default	|	[NCAV/share]	|
|	309	|	last	|	default	|	[Adj. Price / NCAV]	|
|	310	|	last	|	default	|	[Price/NCAV]	|
|	167	|	last	|	point	|	[F-Score]  point	|
|	168	|	last	|	default	|	[Listing history] months	|
|	169	|	1day	|	return	|	[Stock price]  Relative performance  1day	|
|	169	|	15year	|	return	|	[Stock price]  Relative performance  15year	|
|	169	|	5year	|	return	|	[Stock price]  Relative performance  5year	|
|	169	|	1month	|	return	|	[Stock price]  Relative performance  1month	|
|	169	|	7year	|	return	|	[Stock price]  Relative performance  7year	|
|	169	|	6month	|	return	|	[Stock price]  Relative performance  6month	|
|	169	|	10year	|	return	|	[Stock price]  Relative performance  10year	|
|	169	|	3month	|	return	|	[Stock price]  Relative performance  3month	|
|	169	|	3year	|	return	|	[Stock price]  Relative performance  3year	|
|	169	|	1week	|	return	|	[Stock price]  Relative performance  1week	|
|	169	|	1year	|	return	|	[Stock price]  Relative performance  1year	|
|	17	|	15year	|	high	|	[EBIT/EV (%)]  high  15year	|
|	17	|	5year	|	high	|	[EBIT/EV (%)]  high  5year	|
|	17	|	7year	|	high	|	[EBIT/EV (%)]  high  7year	|
|	17	|	10year	|	high	|	[EBIT/EV (%)]  high  10year	|
|	17	|	3year	|	high	|	[EBIT/EV (%)]  high  3year	|
|	17	|	1year	|	high	|	[EBIT/EV (%)]  high  1year	|
|	17	|	last	|	latest	|	[EBIT/EV (%)]  latest	|
|	17	|	15year	|	low	|	[EBIT/EV (%)]  low  15year	|
|	17	|	5year	|	low	|	[EBIT/EV (%)]  low  5year	|
|	17	|	7year	|	low	|	[EBIT/EV (%)]  low  7year	|
|	17	|	10year	|	low	|	[EBIT/EV (%)]  low  10year	|
|	17	|	3year	|	low	|	[EBIT/EV (%)]  low  3year	|
|	17	|	1year	|	low	|	[EBIT/EV (%)]  low  1year	|
|	17	|	15year	|	mean	|	[EBIT/EV (%)]  mean  15year	|
|	17	|	5year	|	mean	|	[EBIT/EV (%)]  mean  5year	|
|	17	|	7year	|	mean	|	[EBIT/EV (%)]  mean  7year	|
|	17	|	10year	|	mean	|	[EBIT/EV (%)]  mean  10year	|
|	17	|	3year	|	mean	|	[EBIT/EV (%)]  mean  3year	|
|	17	|	1year	|	mean	|	[EBIT/EV (%)]  mean  1year	|
|	17	|	15year	|	cagr	|	[EBIT/EV (%)]  cagr  15year	|
|	17	|	5year	|	cagr	|	[EBIT/EV (%)]  cagr  5year	|
|	17	|	7year	|	cagr	|	[EBIT/EV (%)]  cagr  7year	|
|	17	|	10year	|	cagr	|	[EBIT/EV (%)]  cagr  10year	|
|	17	|	3year	|	cagr	|	[EBIT/EV (%)]  cagr  3year	|
|	17	|	1year	|	cagr	|	[EBIT/EV (%)]  cagr  1year	|
|	170	|	1day	|	diff	|	[Volume]  Relative volume  1day	|
|	170	|	50day	|	diff	|	[Volume]  Relative volume  50day	|
|	170	|	5day	|	diff	|	[Volume]  Relative volume  5day	|
|	170	|	10day	|	diff	|	[Volume]  Relative volume  10day	|
|	170	|	20day	|	diff	|	[Volume]  Relative volume  20day	|
|	171	|	last	|	sum	|	[F-Score & Graham]  sum	|
|	172	|	last	|	sum	|	[F-Score & Dividend]  sum	|
|	173	|	last	|	sum	|	[F-Score & Graham & Dividend]  sum	|
|	174	|	15year	|	stabil	|	[Earnings]   stabil  15year	|
|	174	|	5year	|	stabil	|	[Earnings]   stabil  5year	|
|	174	|	7year	|	stabil	|	[Earnings]   stabil  7year	|
|	174	|	10year	|	stabil	|	[Earnings]   stabil  10year	|
|	174	|	3year	|	stabil	|	[Earnings]   stabil  3year	|
|	175	|	15year	|	stabil	|	[EBIT]  stabil  15year	|
|	175	|	5year	|	stabil	|	[EBIT]  stabil  5year	|
|	175	|	7year	|	stabil	|	[EBIT]  stabil  7year	|
|	175	|	10year	|	stabil	|	[EBIT]  stabil  10year	|
|	175	|	3year	|	stabil	|	[EBIT]  stabil  3year	|
|	176	|	15year	|	stabil	|	[EBITDA]  stabil  15year	|
|	176	|	5year	|	stabil	|	[EBITDA]  stabil  5year	|
|	176	|	7year	|	stabil	|	[EBITDA]  stabil  7year	|
|	176	|	10year	|	stabil	|	[EBITDA]  stabil  10year	|
|	176	|	3year	|	stabil	|	[EBITDA]  stabil  3year	|
|	177	|	15year	|	stabil	|	[Dividends]   stabil  15year	|
|	177	|	5year	|	stabil	|	[Dividends]   stabil  5year	|
|	177	|	7year	|	stabil	|	[Dividends]   stabil  7year	|
|	177	|	10year	|	stabil	|	[Dividends]   stabil  10year	|
|	177	|	3year	|	stabil	|	[Dividends]   stabil  3year	|
|	178	|	15year	|	stabil	|	[Cash Flow Stability]  stabil  15year	|
|	178	|	5year	|	stabil	|	[Cash Flow Stability]  stabil  5year	|
|	178	|	7year	|	stabil	|	[Cash Flow Stability]  stabil  7year	|
|	178	|	10year	|	stabil	|	[Cash Flow Stability]  stabil  10year	|
|	178	|	3year	|	stabil	|	[Cash Flow Stability]  stabil  3year	|
|	179	|	15year	|	stabil	|	[Free Cash Flow]  stabil  15year	|
|	179	|	5year	|	stabil	|	[Free Cash Flow]  stabil  5year	|
|	179	|	7year	|	stabil	|	[Free Cash Flow]  stabil  7year	|
|	179	|	10year	|	stabil	|	[Free Cash Flow]  stabil  10year	|
|	179	|	3year	|	stabil	|	[Free Cash Flow]  stabil  3year	|
|	18	|	15year	|	high	|	[P/B-tang]  high  15year	|
|	18	|	5year	|	high	|	[P/B-tang]  high  5year	|
|	18	|	7year	|	high	|	[P/B-tang]  high  7year	|
|	18	|	10year	|	high	|	[P/B-tang]  high  10year	|
|	18	|	3year	|	high	|	[P/B-tang]  high  3year	|
|	18	|	1year	|	high	|	[P/B-tang]  high  1year	|
|	18	|	last	|	latest	|	[P/B-tang]  latest	|
|	18	|	15year	|	low	|	[P/B-tang]  low  15year	|
|	18	|	5year	|	low	|	[P/B-tang]  low  5year	|
|	18	|	7year	|	low	|	[P/B-tang]  low  7year	|
|	18	|	10year	|	low	|	[P/B-tang]  low  10year	|
|	18	|	3year	|	low	|	[P/B-tang]  low  3year	|
|	18	|	1year	|	low	|	[P/B-tang]  low  1year	|
|	18	|	15year	|	mean	|	[P/B-tang]  mean  15year	|
|	18	|	5year	|	mean	|	[P/B-tang]  mean  5year	|
|	18	|	7year	|	mean	|	[P/B-tang]  mean  7year	|
|	18	|	10year	|	mean	|	[P/B-tang]  mean  10year	|
|	18	|	3year	|	mean	|	[P/B-tang]  mean  3year	|
|	18	|	1year	|	mean	|	[P/B-tang]  mean  1year	|
|	18	|	15year	|	cagr	|	[P/B-tang]  cagr  15year	|
|	18	|	5year	|	cagr	|	[P/B-tang]  cagr  5year	|
|	18	|	7year	|	cagr	|	[P/B-tang]  cagr  7year	|
|	18	|	10year	|	cagr	|	[P/B-tang]  cagr  10year	|
|	18	|	3year	|	cagr	|	[P/B-tang]  cagr  3year	|
|	18	|	1year	|	cagr	|	[P/B-tang]  cagr  1year	|
|	180	|	last	|	default	|	[Number of days to next report]	|
|	181	|	last	|	default	|	[Number of days after update]	|
|	19	|	15year	|	high	|	[PEG]  high  15year	|
|	19	|	5year	|	high	|	[PEG]  high  5year	|
|	19	|	7year	|	high	|	[PEG]  high  7year	|
|	19	|	10year	|	high	|	[PEG]  high  10year	|
|	19	|	3year	|	high	|	[PEG]  high  3year	|
|	19	|	1year	|	high	|	[PEG]  high  1year	|
|	19	|	last	|	latest	|	[PEG]  latest	|
|	19	|	15year	|	low	|	[PEG]  low  15year	|
|	19	|	5year	|	low	|	[PEG]  low  5year	|
|	19	|	7year	|	low	|	[PEG]  low  7year	|
|	19	|	10year	|	low	|	[PEG]  low  10year	|
|	19	|	3year	|	low	|	[PEG]  low  3year	|
|	19	|	1year	|	low	|	[PEG]  low  1year	|
|	19	|	15year	|	mean	|	[PEG]  mean  15year	|
|	19	|	5year	|	mean	|	[PEG]  mean  5year	|
|	19	|	7year	|	mean	|	[PEG]  mean  7year	|
|	19	|	10year	|	mean	|	[PEG]  mean  10year	|
|	19	|	3year	|	mean	|	[PEG]  mean  3year	|
|	19	|	1year	|	mean	|	[PEG]  mean  1year	|
|	19	|	15year	|	cagr	|	[PEG]  cagr  15year	|
|	19	|	5year	|	cagr	|	[PEG]  cagr  5year	|
|	19	|	7year	|	cagr	|	[PEG]  cagr  7year	|
|	19	|	10year	|	cagr	|	[PEG]  cagr  10year	|
|	19	|	3year	|	cagr	|	[PEG]  cagr  3year	|
|	19	|	1year	|	cagr	|	[PEG]  cagr  1year	|
|	190	|	last	|	rank	|	[Net-nets]  rank	|
|	2	|	15year	|	high	|	[P/E]  high  15year	|
|	2	|	5year	|	high	|	[P/E]  high  5year	|
|	2	|	7year	|	high	|	[P/E]  high  7year	|
|	2	|	10year	|	high	|	[P/E]  high  10year	|
|	2	|	3year	|	high	|	[P/E]  high  3year	|
|	2	|	1year	|	high	|	[P/E]  high  1year	|
|	2	|	last	|	latest	|	[P/E]  latest	|
|	2	|	15year	|	low	|	[P/E]  low  15year	|
|	2	|	5year	|	low	|	[P/E]  low  5year	|
|	2	|	7year	|	low	|	[P/E]  low  7year	|
|	2	|	10year	|	low	|	[P/E]  low  10year	|
|	2	|	3year	|	low	|	[P/E]  low  3year	|
|	2	|	1year	|	low	|	[P/E]  low  1year	|
|	2	|	15year	|	mean	|	[P/E]  mean  15year	|
|	2	|	5year	|	mean	|	[P/E]  mean  5year	|
|	2	|	7year	|	mean	|	[P/E]  mean  7year	|
|	2	|	10year	|	mean	|	[P/E]  mean  10year	|
|	2	|	3year	|	mean	|	[P/E]  mean  3year	|
|	2	|	1year	|	mean	|	[P/E]  mean  1year	|
|	2	|	15year	|	cagr	|	[P/E]  cagr  15year	|
|	2	|	5year	|	cagr	|	[P/E]  cagr  5year	|
|	2	|	7year	|	cagr	|	[P/E]  cagr  7year	|
|	2	|	10year	|	cagr	|	[P/E]  cagr  10year	|
|	2	|	3year	|	cagr	|	[P/E]  cagr  3year	|
|	2	|	1year	|	cagr	|	[P/E]  cagr  1year	|
|	20	|	15year	|	high	|	[Dividend Payout]  high  15year	|
|	20	|	5year	|	high	|	[Dividend Payout]  high  5year	|
|	20	|	7year	|	high	|	[Dividend Payout]  high  7year	|
|	20	|	10year	|	high	|	[Dividend Payout]  high  10year	|
|	20	|	3year	|	high	|	[Dividend Payout]  high  3year	|
|	20	|	1year	|	high	|	[Dividend Payout]  high  1year	|
|	20	|	last	|	latest	|	[Dividend Payout]  latest	|
|	20	|	15year	|	low	|	[Dividend Payout]  low  15year	|
|	20	|	5year	|	low	|	[Dividend Payout]  low  5year	|
|	20	|	7year	|	low	|	[Dividend Payout]  low  7year	|
|	20	|	10year	|	low	|	[Dividend Payout]  low  10year	|
|	20	|	3year	|	low	|	[Dividend Payout]  low  3year	|
|	20	|	1year	|	low	|	[Dividend Payout]  low  1year	|
|	20	|	15year	|	mean	|	[Dividend Payout]  mean  15year	|
|	20	|	5year	|	mean	|	[Dividend Payout]  mean  5year	|
|	20	|	7year	|	mean	|	[Dividend Payout]  mean  7year	|
|	20	|	10year	|	mean	|	[Dividend Payout]  mean  10year	|
|	20	|	3year	|	mean	|	[Dividend Payout]  mean  3year	|
|	20	|	1year	|	mean	|	[Dividend Payout]  mean  1year	|
|	20	|	15year	|	cagr	|	[Dividend Payout]  cagr  15year	|
|	20	|	5year	|	cagr	|	[Dividend Payout]  cagr  5year	|
|	20	|	7year	|	cagr	|	[Dividend Payout]  cagr  7year	|
|	20	|	10year	|	cagr	|	[Dividend Payout]  cagr  10year	|
|	20	|	3year	|	cagr	|	[Dividend Payout]  cagr  3year	|
|	20	|	1year	|	cagr	|	[Dividend Payout]  cagr  1year	|
|	201	|	last	|	latest	|	[Next Reportdate]  latest	|
|	202	|	last	|	latest	|	[Updated Reportdate]  latest	|
|	203	|	last	|	latest	|	[OMXS30 Stockholm]  latest	|
|	204	|	last	|	latest	|	[OMXH25 Helsingfors]  latest	|
|	205	|	last	|	latest	|	[OMXC20 Köpenhamn]  latest	|
|	206	|	last	|	latest	|	[OSEBX25 Oslo]  latest	|
|	207	|	last	|	latest	|	[Short-Selling]  latest	|
|	208	|	last	|	mean	|	[Short-Selling]  average 1 week	|
|	209	|	last	|	mean	|	[Short-Selling]  average 2 weeks	|
|	21	|	15year	|	sum	|	[YieldOnCost]  sum  15year	|
|	21	|	5year	|	sum	|	[YieldOnCost]  sum  5year	|
|	21	|	7year	|	sum	|	[YieldOnCost]  sum  7year	|
|	21	|	10year	|	sum	|	[YieldOnCost]  sum  10year	|
|	21	|	3year	|	sum	|	[YieldOnCost]  sum  3year	|
|	21	|	1year	|	sum	|	[YieldOnCost]  sum  1year	|
|	210	|	last	|	mean	|	[Short-Selling]  average 1 months	|
|	211	|	last	|	diff	|	[Short-Selling]  change 1 week	|
|	212	|	last	|	diff	|	[Short-Selling]  change 1 months	|
|	213	|	last	|	sum	|	[Buyback] 1 month 	|
|	214	|	last	|	sum	|	[Buyback] 3 months	|
|	215	|	last	|	sum	|	[Buyback] 1 year	|
|	216	|	last	|	latest	|	[Investor]  holdings	|
|	217	|	last	|	latest	|	[Industrivärden]  holdings	|
|	218	|	last	|	latest	|	[Lundbergs]  holdings	|
|	219	|	last	|	latest	|	[Kinnevik]  holdings	|
|	220	|	last	|	latest	|	[Latour]  holdings	|
|	221	|	last	|	latest	|	[Svolder]  holdings	|
|	223	|	last	|	latest	|	[Creades]  holdings	|
|	224	|	last	|	latest	|	[Öresund]  holdings	|
|	225	|	last	|	latest	|	[Traction]  holdings	|
|	226	|	last	|	latest	|	[AllBright]  latest	|
|	227	|	last	|	latest	|	[AllBright]  previous	|
|	228	|	last	|	diff	|	[AllBright]  change	|
|	229	|	last	|	latest	|	[Insider] buy 1 week	|
|	23	|	last	|	latest	|	[FCF growth]  latest	|
|	23	|	last	|	quarter	|	[FCF growth]  quarter	|
|	23	|	15year	|	mean	|	[FCF growth]  mean  15year	|
|	23	|	5year	|	mean	|	[FCF growth]  mean  5year	|
|	23	|	7year	|	mean	|	[FCF growth]  mean  7year	|
|	23	|	10year	|	mean	|	[FCF growth]  mean  10year	|
|	23	|	3year	|	mean	|	[FCF growth]  mean  3year	|
|	23	|	1year	|	mean	|	[FCF growth]  mean  1year	|
|	23	|	15year	|	cagr	|	[FCF growth]  cagr  15year	|
|	23	|	5year	|	cagr	|	[FCF growth]  cagr  5year	|
|	23	|	7year	|	cagr	|	[FCF growth]  cagr  7year	|
|	23	|	10year	|	cagr	|	[FCF growth]  cagr  10year	|
|	23	|	3year	|	cagr	|	[FCF growth]  cagr  3year	|
|	23	|	1year	|	cagr	|	[FCF growth]  cagr  1year	|
|	230	|	last	|	latest	|	[Insider] buy 1 month	|
|	231	|	last	|	latest	|	[Insider] buy 3 months	|
|	232	|	last	|	latest	|	[Insider] buy 1 year	|
|	233	|	last	|	latest	|	[Insider] sell 1 week	|
|	234	|	last	|	latest	|	[Insider] sell 1 month	|
|	235	|	last	|	latest	|	[Insider] sell 3 months	|
|	236	|	last	|	latest	|	[Insider] sell 1 year	|
|	237	|	last	|	latest	|	[Insider] net 1 week	|
|	238	|	last	|	latest	|	[Insider] net 1 month	|
|	239	|	last	|	latest	|	[Insider] net 3 months	|
|	24	|	last	|	latest	|	[FCF margin]  latest	|
|	24	|	15year	|	mean	|	[FCF margin]  mean  15year	|
|	24	|	5year	|	mean	|	[FCF margin]  mean  5year	|
|	24	|	7year	|	mean	|	[FCF margin]  mean  7year	|
|	24	|	10year	|	mean	|	[FCF margin]  mean  10year	|
|	24	|	3year	|	mean	|	[FCF margin]  mean  3year	|
|	24	|	1year	|	mean	|	[FCF margin]  mean  1year	|
|	24	|	15year	|	cagr	|	[FCF margin]  cagr  15year	|
|	24	|	5year	|	cagr	|	[FCF margin]  cagr  5year	|
|	24	|	7year	|	cagr	|	[FCF margin]  cagr  7year	|
|	24	|	10year	|	cagr	|	[FCF margin]  cagr  10year	|
|	24	|	3year	|	cagr	|	[FCF margin]  cagr  3year	|
|	24	|	1year	|	cagr	|	[FCF margin]  cagr  1year	|
|	240	|	last	|	latest	|	[Insider] net 1 year	|
|	241	|	last	|	latest	|	[Shareholders]  largest holders	|
|	242	|	last	|	latest	|	[Shareholders]  second largest 	|
|	243	|	last	|	latest	|	[Shareholders]  third largest	|
|	244	|	last	|	latest	|	[Shareholders]  largest holders votes	|
|	245	|	last	|	latest	|	[Shareholders]  second largest votes	|
|	246	|	last	|	latest	|	[Shareholders]  third largest votes	|
|	247	|	last	|	latest	|	[Shareholders]  largest holders name	|
|	248	|	last	|	latest	|	[Shareholders]  second largest name	|
|	249	|	last	|	latest	|	[Shareholders]  third largest name	|
|	25	|	15year	|	high	|	[Capex %]  high  15year	|
|	25	|	5year	|	high	|	[Capex %]  high  5year	|
|	25	|	7year	|	high	|	[Capex %]  high  7year	|
|	25	|	10year	|	high	|	[Capex %]  high  10year	|
|	25	|	3year	|	high	|	[Capex %]  high  3year	|
|	25	|	1year	|	high	|	[Capex %]  high  1year	|
|	25	|	last	|	latest	|	[Capex %]  latest	|
|	25	|	15year	|	low	|	[Capex %]  low  15year	|
|	25	|	5year	|	low	|	[Capex %]  low  5year	|
|	25	|	7year	|	low	|	[Capex %]  low  7year	|
|	25	|	10year	|	low	|	[Capex %]  low  10year	|
|	25	|	3year	|	low	|	[Capex %]  low  3year	|
|	25	|	1year	|	low	|	[Capex %]  low  1year	|
|	25	|	15year	|	mean	|	[Capex %]  mean  15year	|
|	25	|	5year	|	mean	|	[Capex %]  mean  5year	|
|	25	|	7year	|	mean	|	[Capex %]  mean  7year	|
|	25	|	10year	|	mean	|	[Capex %]  mean  10year	|
|	25	|	3year	|	mean	|	[Capex %]  mean  3year	|
|	25	|	1year	|	mean	|	[Capex %]  mean  1year	|
|	25	|	15year	|	cagr	|	[Capex %]  cagr  15year	|
|	25	|	5year	|	cagr	|	[Capex %]  cagr  5year	|
|	25	|	7year	|	cagr	|	[Capex %]  cagr  7year	|
|	25	|	10year	|	cagr	|	[Capex %]  cagr  10year	|
|	25	|	3year	|	cagr	|	[Capex %]  cagr  3year	|
|	25	|	1year	|	cagr	|	[Capex %]  cagr  1year	|
|	250	|	last	|	latest	|	[Lannebo Sweden]  holdings	|
|	251	|	last	|	diff	|	[Lannebo Sweden]  change	|
|	252	|	last	|	latest	|	[Lannebo Smallcap]   holdings	|
|	253	|	last	|	diff	|	[Lannebo Smallcap]   change	|
|	254	|	last	|	latest	|	[Carnegie Sweden] holdings	|
|	255	|	last	|	diff	|	[Carnegie Sweden]  change	|
|	256	|	last	|	latest	|	[Carnegie Smallcap]  holdings	|
|	257	|	last	|	diff	|	[Carnegie Smallcap]  change	|
|	258	|	last	|	latest	|	[Didner & Gerge Aktiefond]  holdings	|
|	259	|	last	|	diff	|	[Didner & Gerge Aktiefond]  change	|
|	26	|	15year	|	high	|	[Dividend/FCF]  high  15year	|
|	26	|	5year	|	high	|	[Dividend/FCF]  high  5year	|
|	26	|	7year	|	high	|	[Dividend/FCF]  high  7year	|
|	26	|	10year	|	high	|	[Dividend/FCF]  high  10year	|
|	26	|	3year	|	high	|	[Dividend/FCF]  high  3year	|
|	26	|	1year	|	high	|	[Dividend/FCF]  high  1year	|
|	26	|	last	|	latest	|	[Dividend/FCF]  latest	|
|	26	|	15year	|	low	|	[Dividend/FCF]  low  15year	|
|	26	|	5year	|	low	|	[Dividend/FCF]  low  5year	|
|	26	|	7year	|	low	|	[Dividend/FCF]  low  7year	|
|	26	|	10year	|	low	|	[Dividend/FCF]  low  10year	|
|	26	|	3year	|	low	|	[Dividend/FCF]  low  3year	|
|	26	|	1year	|	low	|	[Dividend/FCF]  low  1year	|
|	26	|	15year	|	mean	|	[Dividend/FCF]  mean  15year	|
|	26	|	5year	|	mean	|	[Dividend/FCF]  mean  5year	|
|	26	|	7year	|	mean	|	[Dividend/FCF]  mean  7year	|
|	26	|	10year	|	mean	|	[Dividend/FCF]  mean  10year	|
|	26	|	3year	|	mean	|	[Dividend/FCF]  mean  3year	|
|	26	|	1year	|	mean	|	[Dividend/FCF]  mean  1year	|
|	26	|	15year	|	cagr	|	[Dividend/FCF]  cagr  15year	|
|	26	|	5year	|	cagr	|	[Dividend/FCF]  cagr  5year	|
|	26	|	7year	|	cagr	|	[Dividend/FCF]  cagr  7year	|
|	26	|	10year	|	cagr	|	[Dividend/FCF]  cagr  10year	|
|	26	|	3year	|	cagr	|	[Dividend/FCF]  cagr  3year	|
|	26	|	1year	|	cagr	|	[Dividend/FCF]  cagr  1year	|
|	260	|	last	|	latest	|	[Didner & Gerge Smallcap]  holdings	|
|	261	|	last	|	latest	|	[Didner & Gerge Smallcap]  change	|
|	262	|	last	|	latest	|	[Didner & Gerge Microcap]  holdings	|
|	263	|	last	|	latest	|	[Didner & Gerge Microcap]  change	|
|	264	|	last	|	latest	|	[Spiltan Sweden] holdings	|
|	265	|	last	|	latest	|	[Spiltan Sweden]  change	|
|	266	|	last	|	latest	|	[Spiltan Dalarna] holdings	|
|	267	|	last	|	latest	|	[Spiltan Dalarna]  change	|
|	268	|	last	|	latest	|	[Spiltan Smaland] holdings	|
|	269	|	last	|	latest	|	[Spiltan Smaland]  change	|
|	27	|	15year	|	high	|	[Earnings/FCF]  high  15year	|
|	27	|	5year	|	high	|	[Earnings/FCF]  high  5year	|
|	27	|	7year	|	high	|	[Earnings/FCF]  high  7year	|
|	27	|	10year	|	high	|	[Earnings/FCF]  high  10year	|
|	27	|	3year	|	high	|	[Earnings/FCF]  high  3year	|
|	27	|	1year	|	high	|	[Earnings/FCF]  high  1year	|
|	27	|	last	|	latest	|	[Earnings/FCF]  latest	|
|	27	|	15year	|	low	|	[Earnings/FCF]  low  15year	|
|	27	|	5year	|	low	|	[Earnings/FCF]  low  5year	|
|	27	|	7year	|	low	|	[Earnings/FCF]  low  7year	|
|	27	|	10year	|	low	|	[Earnings/FCF]  low  10year	|
|	27	|	3year	|	low	|	[Earnings/FCF]  low  3year	|
|	27	|	1year	|	low	|	[Earnings/FCF]  low  1year	|
|	27	|	15year	|	mean	|	[Earnings/FCF]  mean  15year	|
|	27	|	5year	|	mean	|	[Earnings/FCF]  mean  5year	|
|	27	|	7year	|	mean	|	[Earnings/FCF]  mean  7year	|
|	27	|	10year	|	mean	|	[Earnings/FCF]  mean  10year	|
|	27	|	3year	|	mean	|	[Earnings/FCF]  mean  3year	|
|	27	|	1year	|	mean	|	[Earnings/FCF]  mean  1year	|
|	27	|	15year	|	cagr	|	[Earnings/FCF]  cagr  15year	|
|	27	|	5year	|	cagr	|	[Earnings/FCF]  cagr  5year	|
|	27	|	7year	|	cagr	|	[Earnings/FCF]  cagr  7year	|
|	27	|	10year	|	cagr	|	[Earnings/FCF]  cagr  10year	|
|	27	|	3year	|	cagr	|	[Earnings/FCF]  cagr  3year	|
|	27	|	1year	|	cagr	|	[Earnings/FCF]  cagr  1year	|
|	270	|	last	|	latest	|	[Avanza Zero]  holdings	|
|	271	|	last	|	latest	|	[Avanza Zero]  change	|
|	272	|	last	|	latest	|	[Nordnet Superfond]  holdings	|
|	273	|	last	|	latest	|	[Nordnet Superfond]  change	|
|	274	|	last	|	latest	|	[Investmentcompany]  net assets value	|
|	275	|	last	|	latest	|	[Investmentcompany]  discount	|
|	276	|	last	|	latest	|	[Investmentcompany]  discount change 3 month	|
|	277	|	last	|	latest	|	[Real Estate] net assets value	|
|	278	|	last	|	latest	|	[Real Estate] interest coverage ratio	|
|	279	|	last	|	latest	|	[Real Estate]  loan-to-value-ratio	|
|	28	|	15year	|	high	|	[Gross margin]  high  15year	|
|	28	|	5year	|	high	|	[Gross margin]  high  5year	|
|	28	|	7year	|	high	|	[Gross margin]  high  7year	|
|	28	|	10year	|	high	|	[Gross margin]  high  10year	|
|	28	|	3year	|	high	|	[Gross margin]  high  3year	|
|	28	|	1year	|	high	|	[Gross margin]  high  1year	|
|	28	|	last	|	latest	|	[Gross margin]  latest	|
|	28	|	15year	|	low	|	[Gross margin]  low  15year	|
|	28	|	5year	|	low	|	[Gross margin]  low  5year	|
|	28	|	7year	|	low	|	[Gross margin]  low  7year	|
|	28	|	10year	|	low	|	[Gross margin]  low  10year	|
|	28	|	3year	|	low	|	[Gross margin]  low  3year	|
|	28	|	1year	|	low	|	[Gross margin]  low  1year	|
|	28	|	15year	|	mean	|	[Gross margin]  mean  15year	|
|	28	|	5year	|	mean	|	[Gross margin]  mean  5year	|
|	28	|	7year	|	mean	|	[Gross margin]  mean  7year	|
|	28	|	10year	|	mean	|	[Gross margin]  mean  10year	|
|	28	|	3year	|	mean	|	[Gross margin]  mean  3year	|
|	28	|	1year	|	mean	|	[Gross margin]  mean  1year	|
|	28	|	15year	|	cagr	|	[Gross margin]  cagr  15year	|
|	28	|	5year	|	cagr	|	[Gross margin]  cagr  5year	|
|	28	|	7year	|	cagr	|	[Gross margin]  cagr  7year	|
|	28	|	10year	|	cagr	|	[Gross margin]  cagr  10year	|
|	28	|	3year	|	cagr	|	[Gross margin]  cagr  3year	|
|	28	|	1year	|	cagr	|	[Gross margin]  cagr  1year	|
|	280	|	last	|	latest	|	[Real Estate]  occupancy rate	|
|	281	|	last	|	latest	|	[Real Estate] net operating income million	|
|	282	|	last	|	latest	|	[Real Estate] net operating income per share	|
|	283	|	last	|	latest	|	[Real Estate] net operating margin	|
|	284	|	last	|	latest	|	[Real Estate]  property profit million	|
|	285	|	last	|	latest	|	[Real Estate]  property profit per share	|
|	286	|	last	|	latest	|	[Real Estate]  property profit margin	|
|	287	|	last	|	latest	|	[Real Estate]  nav discount	|
|	288	|	last	|	latest	|	[Real Estate]  P / net operating	|
|	289	|	last	|	latest	|	[Real Estate]  P / property profit	|
|	29	|	15year	|	high	|	[Operating margin]  high  15year	|
|	29	|	5year	|	high	|	[Operating margin]  high  5year	|
|	29	|	7year	|	high	|	[Operating margin]  high  7year	|
|	29	|	10year	|	high	|	[Operating margin]  high  10year	|
|	29	|	3year	|	high	|	[Operating margin]  high  3year	|
|	29	|	1year	|	high	|	[Operating margin]  high  1year	|
|	29	|	last	|	latest	|	[Operating margin]  latest	|
|	29	|	15year	|	low	|	[Operating margin]  low  15year	|
|	29	|	5year	|	low	|	[Operating margin]  low  5year	|
|	29	|	7year	|	low	|	[Operating margin]  low  7year	|
|	29	|	10year	|	low	|	[Operating margin]  low  10year	|
|	29	|	3year	|	low	|	[Operating margin]  low  3year	|
|	29	|	1year	|	low	|	[Operating margin]  low  1year	|
|	29	|	15year	|	mean	|	[Operating margin]  mean  15year	|
|	29	|	5year	|	mean	|	[Operating margin]  mean  5year	|
|	29	|	7year	|	mean	|	[Operating margin]  mean  7year	|
|	29	|	10year	|	mean	|	[Operating margin]  mean  10year	|
|	29	|	3year	|	mean	|	[Operating margin]  mean  3year	|
|	29	|	1year	|	mean	|	[Operating margin]  mean  1year	|
|	29	|	15year	|	cagr	|	[Operating margin]  cagr  15year	|
|	29	|	5year	|	cagr	|	[Operating margin]  cagr  5year	|
|	29	|	7year	|	cagr	|	[Operating margin]  cagr  7year	|
|	29	|	10year	|	cagr	|	[Operating margin]  cagr  10year	|
|	29	|	3year	|	cagr	|	[Operating margin]  cagr  3year	|
|	29	|	1year	|	cagr	|	[Operating margin]  cagr  1year	|
|	290	|	last	|	latest	|	[Banks]  C/I-Ratio	|
|	291	|	last	|	latest	|	[Banks]  Credit losses	|
|	292	|	last	|	latest	|	[Banks]  Common Equity Tier 1	|
|	293	|	last	|	latest	|	[Banks]  Tier 1 capital	|
|	294	|	last	|	latest	|	[Banks]  Capital adequacy	|
|	295	|	last	|	latest	|	[Banks]  Deposits / Lendings	|
|	296	|	last	|	latest	|	[Banks]  Liquidity Coverage Ratio (LCR)	|
|	3	|	15year	|	high	|	[P/S]  high  15year	|
|	3	|	5year	|	high	|	[P/S]  high  5year	|
|	3	|	7year	|	high	|	[P/S]  high  7year	|
|	3	|	10year	|	high	|	[P/S]  high  10year	|
|	3	|	3year	|	high	|	[P/S]  high  3year	|
|	3	|	1year	|	high	|	[P/S]  high  1year	|
|	3	|	last	|	latest	|	[P/S]  latest	|
|	3	|	15year	|	low	|	[P/S]  low  15year	|
|	3	|	5year	|	low	|	[P/S]  low  5year	|
|	3	|	7year	|	low	|	[P/S]  low  7year	|
|	3	|	10year	|	low	|	[P/S]  low  10year	|
|	3	|	3year	|	low	|	[P/S]  low  3year	|
|	3	|	1year	|	low	|	[P/S]  low  1year	|
|	3	|	15year	|	mean	|	[P/S]  mean  15year	|
|	3	|	5year	|	mean	|	[P/S]  mean  5year	|
|	3	|	7year	|	mean	|	[P/S]  mean  7year	|
|	3	|	10year	|	mean	|	[P/S]  mean  10year	|
|	3	|	3year	|	mean	|	[P/S]  mean  3year	|
|	3	|	1year	|	mean	|	[P/S]  mean  1year	|
|	3	|	15year	|	cagr	|	[P/S]  cagr  15year	|
|	3	|	5year	|	cagr	|	[P/S]  cagr  5year	|
|	3	|	7year	|	cagr	|	[P/S]  cagr  7year	|
|	3	|	10year	|	cagr	|	[P/S]  cagr  10year	|
|	3	|	3year	|	cagr	|	[P/S]  cagr  3year	|
|	3	|	1year	|	cagr	|	[P/S]  cagr  1year	|
|	30	|	15year	|	high	|	[Profit margin]  high  15year	|
|	30	|	5year	|	high	|	[Profit margin]  high  5year	|
|	30	|	7year	|	high	|	[Profit margin]  high  7year	|
|	30	|	10year	|	high	|	[Profit margin]  high  10year	|
|	30	|	3year	|	high	|	[Profit margin]  high  3year	|
|	30	|	1year	|	high	|	[Profit margin]  high  1year	|
|	30	|	last	|	latest	|	[Profit margin]  latest	|
|	30	|	15year	|	low	|	[Profit margin]  low  15year	|
|	30	|	5year	|	low	|	[Profit margin]  low  5year	|
|	30	|	7year	|	low	|	[Profit margin]  low  7year	|
|	30	|	10year	|	low	|	[Profit margin]  low  10year	|
|	30	|	3year	|	low	|	[Profit margin]  low  3year	|
|	30	|	1year	|	low	|	[Profit margin]  low  1year	|
|	30	|	15year	|	mean	|	[Profit margin]  mean  15year	|
|	30	|	5year	|	mean	|	[Profit margin]  mean  5year	|
|	30	|	7year	|	mean	|	[Profit margin]  mean  7year	|
|	30	|	10year	|	mean	|	[Profit margin]  mean  10year	|
|	30	|	3year	|	mean	|	[Profit margin]  mean  3year	|
|	30	|	1year	|	mean	|	[Profit margin]  mean  1year	|
|	30	|	15year	|	cagr	|	[Profit margin]  cagr  15year	|
|	30	|	5year	|	cagr	|	[Profit margin]  cagr  5year	|
|	30	|	7year	|	cagr	|	[Profit margin]  cagr  7year	|
|	30	|	10year	|	cagr	|	[Profit margin]  cagr  10year	|
|	30	|	3year	|	cagr	|	[Profit margin]  cagr  3year	|
|	30	|	1year	|	cagr	|	[Profit margin]  cagr  1year	|
|	31	|	15year	|	high	|	[FCF margin]  high  15year	|
|	31	|	5year	|	high	|	[FCF margin]  high  5year	|
|	31	|	7year	|	high	|	[FCF margin]  high  7year	|
|	31	|	10year	|	high	|	[FCF margin]  high  10year	|
|	31	|	3year	|	high	|	[FCF margin]  high  3year	|
|	31	|	1year	|	high	|	[FCF margin]  high  1year	|
|	31	|	last	|	latest	|	[FCF margin]  latest	|
|	31	|	15year	|	low	|	[FCF margin]  low  15year	|
|	31	|	5year	|	low	|	[FCF margin]  low  5year	|
|	31	|	7year	|	low	|	[FCF margin]  low  7year	|
|	31	|	10year	|	low	|	[FCF margin]  low  10year	|
|	31	|	3year	|	low	|	[FCF margin]  low  3year	|
|	31	|	1year	|	low	|	[FCF margin]  low  1year	|
|	31	|	15year	|	mean	|	[FCF margin]  mean  15year	|
|	31	|	5year	|	mean	|	[FCF margin]  mean  5year	|
|	31	|	7year	|	mean	|	[FCF margin]  mean  7year	|
|	31	|	10year	|	mean	|	[FCF margin]  mean  10year	|
|	31	|	3year	|	mean	|	[FCF margin]  mean  3year	|
|	31	|	1year	|	mean	|	[FCF margin]  mean  1year	|
|	31	|	15year	|	cagr	|	[FCF margin]  cagr  15year	|
|	31	|	5year	|	cagr	|	[FCF margin]  cagr  5year	|
|	31	|	7year	|	cagr	|	[FCF margin]  cagr  7year	|
|	31	|	10year	|	cagr	|	[FCF margin]  cagr  10year	|
|	31	|	3year	|	cagr	|	[FCF margin]  cagr  3year	|
|	31	|	1year	|	cagr	|	[FCF margin]  cagr  1year	|
|	32	|	15year	|	high	|	[EBITDA margin]  high  15year	|
|	32	|	5year	|	high	|	[EBITDA margin]  high  5year	|
|	32	|	7year	|	high	|	[EBITDA margin]  high  7year	|
|	32	|	10year	|	high	|	[EBITDA margin]  high  10year	|
|	32	|	3year	|	high	|	[EBITDA margin]  high  3year	|
|	32	|	1year	|	high	|	[EBITDA margin]  high  1year	|
|	32	|	last	|	latest	|	[EBITDA margin]  latest	|
|	32	|	15year	|	low	|	[EBITDA margin]  low  15year	|
|	32	|	5year	|	low	|	[EBITDA margin]  low  5year	|
|	32	|	7year	|	low	|	[EBITDA margin]  low  7year	|
|	32	|	10year	|	low	|	[EBITDA margin]  low  10year	|
|	32	|	3year	|	low	|	[EBITDA margin]  low  3year	|
|	32	|	1year	|	low	|	[EBITDA margin]  low  1year	|
|	32	|	15year	|	mean	|	[EBITDA margin]  mean  15year	|
|	32	|	5year	|	mean	|	[EBITDA margin]  mean  5year	|
|	32	|	7year	|	mean	|	[EBITDA margin]  mean  7year	|
|	32	|	10year	|	mean	|	[EBITDA margin]  mean  10year	|
|	32	|	3year	|	mean	|	[EBITDA margin]  mean  3year	|
|	32	|	1year	|	mean	|	[EBITDA margin]  mean  1year	|
|	32	|	15year	|	cagr	|	[EBITDA margin]  cagr  15year	|
|	32	|	5year	|	cagr	|	[EBITDA margin]  cagr  5year	|
|	32	|	7year	|	cagr	|	[EBITDA margin]  cagr  7year	|
|	32	|	10year	|	cagr	|	[EBITDA margin]  cagr  10year	|
|	32	|	3year	|	cagr	|	[EBITDA margin]  cagr  3year	|
|	32	|	1year	|	cagr	|	[EBITDA margin]  cagr  1year	|
|	33	|	15year	|	high	|	[Return on Equity ]  high  15year	|
|	33	|	5year	|	high	|	[Return on Equity ]  high  5year	|
|	33	|	7year	|	high	|	[Return on Equity ]  high  7year	|
|	33	|	10year	|	high	|	[Return on Equity ]  high  10year	|
|	33	|	3year	|	high	|	[Return on Equity ]  high  3year	|
|	33	|	1year	|	high	|	[Return on Equity ]  high  1year	|
|	33	|	last	|	latest	|	[Return on Equity ]  latest	|
|	33	|	15year	|	low	|	[Return on Equity ]  low  15year	|
|	33	|	5year	|	low	|	[Return on Equity ]  low  5year	|
|	33	|	7year	|	low	|	[Return on Equity ]  low  7year	|
|	33	|	10year	|	low	|	[Return on Equity ]  low  10year	|
|	33	|	3year	|	low	|	[Return on Equity ]  low  3year	|
|	33	|	1year	|	low	|	[Return on Equity ]  low  1year	|
|	33	|	15year	|	mean	|	[Return on Equity ]  mean  15year	|
|	33	|	5year	|	mean	|	[Return on Equity ]  mean  5year	|
|	33	|	7year	|	mean	|	[Return on Equity ]  mean  7year	|
|	33	|	10year	|	mean	|	[Return on Equity ]  mean  10year	|
|	33	|	3year	|	mean	|	[Return on Equity ]  mean  3year	|
|	33	|	1year	|	mean	|	[Return on Equity ]  mean  1year	|
|	33	|	15year	|	cagr	|	[Return on Equity ]  cagr  15year	|
|	33	|	5year	|	cagr	|	[Return on Equity ]  cagr  5year	|
|	33	|	7year	|	cagr	|	[Return on Equity ]  cagr  7year	|
|	33	|	10year	|	cagr	|	[Return on Equity ]  cagr  10year	|
|	33	|	3year	|	cagr	|	[Return on Equity ]  cagr  3year	|
|	33	|	1year	|	cagr	|	[Return on Equity ]  cagr  1year	|
|	34	|	15year	|	high	|	[Return on Assets]  high  15year	|
|	34	|	5year	|	high	|	[Return on Assets]  high  5year	|
|	34	|	7year	|	high	|	[Return on Assets]  high  7year	|
|	34	|	10year	|	high	|	[Return on Assets]  high  10year	|
|	34	|	3year	|	high	|	[Return on Assets]  high  3year	|
|	34	|	1year	|	high	|	[Return on Assets]  high  1year	|
|	34	|	last	|	latest	|	[Return on Assets]  latest	|
|	34	|	15year	|	low	|	[Return on Assets]  low  15year	|
|	34	|	5year	|	low	|	[Return on Assets]  low  5year	|
|	34	|	7year	|	low	|	[Return on Assets]  low  7year	|
|	34	|	10year	|	low	|	[Return on Assets]  low  10year	|
|	34	|	3year	|	low	|	[Return on Assets]  low  3year	|
|	34	|	1year	|	low	|	[Return on Assets]  low  1year	|
|	34	|	15year	|	mean	|	[Return on Assets]  mean  15year	|
|	34	|	5year	|	mean	|	[Return on Assets]  mean  5year	|
|	34	|	7year	|	mean	|	[Return on Assets]  mean  7year	|
|	34	|	10year	|	mean	|	[Return on Assets]  mean  10year	|
|	34	|	3year	|	mean	|	[Return on Assets]  mean  3year	|
|	34	|	1year	|	mean	|	[Return on Assets]  mean  1year	|
|	34	|	15year	|	cagr	|	[Return on Assets]  cagr  15year	|
|	34	|	5year	|	cagr	|	[Return on Assets]  cagr  5year	|
|	34	|	7year	|	cagr	|	[Return on Assets]  cagr  7year	|
|	34	|	10year	|	cagr	|	[Return on Assets]  cagr  10year	|
|	34	|	3year	|	cagr	|	[Return on Assets]  cagr  3year	|
|	34	|	1year	|	cagr	|	[Return on Assets]  cagr  1year	|
|	35	|	15year	|	high	|	[Return on tangible assets ]  high  15year	|
|	35	|	5year	|	high	|	[Return on tangible assets ]  high  5year	|
|	35	|	7year	|	high	|	[Return on tangible assets ]  high  7year	|
|	35	|	10year	|	high	|	[Return on tangible assets ]  high  10year	|
|	35	|	3year	|	high	|	[Return on tangible assets ]  high  3year	|
|	35	|	1year	|	high	|	[Return on tangible assets ]  high  1year	|
|	35	|	last	|	latest	|	[Return on tangible assets ]  latest	|
|	35	|	15year	|	low	|	[Return on tangible assets ]  low  15year	|
|	35	|	5year	|	low	|	[Return on tangible assets ]  low  5year	|
|	35	|	7year	|	low	|	[Return on tangible assets ]  low  7year	|
|	35	|	10year	|	low	|	[Return on tangible assets ]  low  10year	|
|	35	|	3year	|	low	|	[Return on tangible assets ]  low  3year	|
|	35	|	1year	|	low	|	[Return on tangible assets ]  low  1year	|
|	35	|	15year	|	mean	|	[Return on tangible assets ]  mean  15year	|
|	35	|	5year	|	mean	|	[Return on tangible assets ]  mean  5year	|
|	35	|	7year	|	mean	|	[Return on tangible assets ]  mean  7year	|
|	35	|	10year	|	mean	|	[Return on tangible assets ]  mean  10year	|
|	35	|	3year	|	mean	|	[Return on tangible assets ]  mean  3year	|
|	35	|	1year	|	mean	|	[Return on tangible assets ]  mean  1year	|
|	35	|	15year	|	cagr	|	[Return on tangible assets ]  cagr  15year	|
|	35	|	5year	|	cagr	|	[Return on tangible assets ]  cagr  5year	|
|	35	|	7year	|	cagr	|	[Return on tangible assets ]  cagr  7year	|
|	35	|	10year	|	cagr	|	[Return on tangible assets ]  cagr  10year	|
|	35	|	3year	|	cagr	|	[Return on tangible assets ]  cagr  3year	|
|	35	|	1year	|	cagr	|	[Return on tangible assets ]  cagr  1year	|
|	36	|	15year	|	high	|	[Return on Capital]  high  15year	|
|	36	|	5year	|	high	|	[Return on Capital]  high  5year	|
|	36	|	7year	|	high	|	[Return on Capital]  high  7year	|
|	36	|	10year	|	high	|	[Return on Capital]  high  10year	|
|	36	|	3year	|	high	|	[Return on Capital]  high  3year	|
|	36	|	1year	|	high	|	[Return on Capital]  high  1year	|
|	36	|	last	|	latest	|	[Return on Capital]  latest	|
|	36	|	15year	|	low	|	[Return on Capital]  low  15year	|
|	36	|	5year	|	low	|	[Return on Capital]  low  5year	|
|	36	|	7year	|	low	|	[Return on Capital]  low  7year	|
|	36	|	10year	|	low	|	[Return on Capital]  low  10year	|
|	36	|	3year	|	low	|	[Return on Capital]  low  3year	|
|	36	|	1year	|	low	|	[Return on Capital]  low  1year	|
|	36	|	15year	|	mean	|	[Return on Capital]  mean  15year	|
|	36	|	5year	|	mean	|	[Return on Capital]  mean  5year	|
|	36	|	7year	|	mean	|	[Return on Capital]  mean  7year	|
|	36	|	10year	|	mean	|	[Return on Capital]  mean  10year	|
|	36	|	3year	|	mean	|	[Return on Capital]  mean  3year	|
|	36	|	1year	|	mean	|	[Return on Capital]  mean  1year	|
|	36	|	15year	|	cagr	|	[Return on Capital]  cagr  15year	|
|	36	|	5year	|	cagr	|	[Return on Capital]  cagr  5year	|
|	36	|	7year	|	cagr	|	[Return on Capital]  cagr  7year	|
|	36	|	10year	|	cagr	|	[Return on Capital]  cagr  10year	|
|	36	|	3year	|	cagr	|	[Return on Capital]  cagr  3year	|
|	36	|	1year	|	cagr	|	[Return on Capital]  cagr  1year	|
|	37	|	15year	|	high	|	[Return on Invested capital]  high  15year	|
|	37	|	5year	|	high	|	[Return on Invested capital]  high  5year	|
|	37	|	7year	|	high	|	[Return on Invested capital]  high  7year	|
|	37	|	10year	|	high	|	[Return on Invested capital]  high  10year	|
|	37	|	3year	|	high	|	[Return on Invested capital]  high  3year	|
|	37	|	1year	|	high	|	[Return on Invested capital]  high  1year	|
|	37	|	last	|	latest	|	[Return on Invested capital]  latest	|
|	37	|	15year	|	low	|	[Return on Invested capital]  low  15year	|
|	37	|	5year	|	low	|	[Return on Invested capital]  low  5year	|
|	37	|	7year	|	low	|	[Return on Invested capital]  low  7year	|
|	37	|	10year	|	low	|	[Return on Invested capital]  low  10year	|
|	37	|	3year	|	low	|	[Return on Invested capital]  low  3year	|
|	37	|	1year	|	low	|	[Return on Invested capital]  low  1year	|
|	37	|	15year	|	mean	|	[Return on Invested capital]  mean  15year	|
|	37	|	5year	|	mean	|	[Return on Invested capital]  mean  5year	|
|	37	|	7year	|	mean	|	[Return on Invested capital]  mean  7year	|
|	37	|	10year	|	mean	|	[Return on Invested capital]  mean  10year	|
|	37	|	3year	|	mean	|	[Return on Invested capital]  mean  3year	|
|	37	|	1year	|	mean	|	[Return on Invested capital]  mean  1year	|
|	37	|	15year	|	cagr	|	[Return on Invested capital]  cagr  15year	|
|	37	|	5year	|	cagr	|	[Return on Invested capital]  cagr  5year	|
|	37	|	7year	|	cagr	|	[Return on Invested capital]  cagr  7year	|
|	37	|	10year	|	cagr	|	[Return on Invested capital]  cagr  10year	|
|	37	|	3year	|	cagr	|	[Return on Invested capital]  cagr  3year	|
|	37	|	1year	|	cagr	|	[Return on Invested capital]  cagr  1year	|
|	38	|	15year	|	high	|	[Assets Turnover]  high  15year	|
|	38	|	5year	|	high	|	[Assets Turnover]  high  5year	|
|	38	|	7year	|	high	|	[Assets Turnover]  high  7year	|
|	38	|	10year	|	high	|	[Assets Turnover]  high  10year	|
|	38	|	3year	|	high	|	[Assets Turnover]  high  3year	|
|	38	|	1year	|	high	|	[Assets Turnover]  high  1year	|
|	38	|	last	|	latest	|	[Assets Turnover]  latest	|
|	38	|	15year	|	low	|	[Assets Turnover]  low  15year	|
|	38	|	5year	|	low	|	[Assets Turnover]  low  5year	|
|	38	|	7year	|	low	|	[Assets Turnover]  low  7year	|
|	38	|	10year	|	low	|	[Assets Turnover]  low  10year	|
|	38	|	3year	|	low	|	[Assets Turnover]  low  3year	|
|	38	|	1year	|	low	|	[Assets Turnover]  low  1year	|
|	38	|	15year	|	mean	|	[Assets Turnover]  mean  15year	|
|	38	|	5year	|	mean	|	[Assets Turnover]  mean  5year	|
|	38	|	7year	|	mean	|	[Assets Turnover]  mean  7year	|
|	38	|	10year	|	mean	|	[Assets Turnover]  mean  10year	|
|	38	|	3year	|	mean	|	[Assets Turnover]  mean  3year	|
|	38	|	1year	|	mean	|	[Assets Turnover]  mean  1year	|
|	38	|	15year	|	cagr	|	[Assets Turnover]  cagr  15year	|
|	38	|	5year	|	cagr	|	[Assets Turnover]  cagr  5year	|
|	38	|	7year	|	cagr	|	[Assets Turnover]  cagr  7year	|
|	38	|	10year	|	cagr	|	[Assets Turnover]  cagr  10year	|
|	38	|	3year	|	cagr	|	[Assets Turnover]  cagr  3year	|
|	38	|	1year	|	cagr	|	[Assets Turnover]  cagr  1year	|
|	39	|	15year	|	high	|	[Equity ratio]  high  15year	|
|	39	|	5year	|	high	|	[Equity ratio]  high  5year	|
|	39	|	7year	|	high	|	[Equity ratio]  high  7year	|
|	39	|	10year	|	high	|	[Equity ratio]  high  10year	|
|	39	|	3year	|	high	|	[Equity ratio]  high  3year	|
|	39	|	1year	|	high	|	[Equity ratio]  high  1year	|
|	39	|	last	|	latest	|	[Equity ratio]  latest	|
|	39	|	15year	|	low	|	[Equity ratio]  low  15year	|
|	39	|	5year	|	low	|	[Equity ratio]  low  5year	|
|	39	|	7year	|	low	|	[Equity ratio]  low  7year	|
|	39	|	10year	|	low	|	[Equity ratio]  low  10year	|
|	39	|	3year	|	low	|	[Equity ratio]  low  3year	|
|	39	|	1year	|	low	|	[Equity ratio]  low  1year	|
|	39	|	15year	|	mean	|	[Equity ratio]  mean  15year	|
|	39	|	5year	|	mean	|	[Equity ratio]  mean  5year	|
|	39	|	7year	|	mean	|	[Equity ratio]  mean  7year	|
|	39	|	10year	|	mean	|	[Equity ratio]  mean  10year	|
|	39	|	3year	|	mean	|	[Equity ratio]  mean  3year	|
|	39	|	1year	|	mean	|	[Equity ratio]  mean  1year	|
|	39	|	15year	|	cagr	|	[Equity ratio]  cagr  15year	|
|	39	|	5year	|	cagr	|	[Equity ratio]  cagr  5year	|
|	39	|	7year	|	cagr	|	[Equity ratio]  cagr  7year	|
|	39	|	10year	|	cagr	|	[Equity ratio]  cagr  10year	|
|	39	|	3year	|	cagr	|	[Equity ratio]  cagr  3year	|
|	39	|	1year	|	cagr	|	[Equity ratio]  cagr  1year	|
|	4	|	15year	|	high	|	[P/B]  high  15year	|
|	4	|	5year	|	high	|	[P/B]  high  5year	|
|	4	|	7year	|	high	|	[P/B]  high  7year	|
|	4	|	10year	|	high	|	[P/B]  high  10year	|
|	4	|	3year	|	high	|	[P/B]  high  3year	|
|	4	|	1year	|	high	|	[P/B]  high  1year	|
|	4	|	last	|	latest	|	[P/B]  latest	|
|	4	|	15year	|	low	|	[P/B]  low  15year	|
|	4	|	5year	|	low	|	[P/B]  low  5year	|
|	4	|	7year	|	low	|	[P/B]  low  7year	|
|	4	|	10year	|	low	|	[P/B]  low  10year	|
|	4	|	3year	|	low	|	[P/B]  low  3year	|
|	4	|	1year	|	low	|	[P/B]  low  1year	|
|	4	|	15year	|	mean	|	[P/B]  mean  15year	|
|	4	|	5year	|	mean	|	[P/B]  mean  5year	|
|	4	|	7year	|	mean	|	[P/B]  mean  7year	|
|	4	|	10year	|	mean	|	[P/B]  mean  10year	|
|	4	|	3year	|	mean	|	[P/B]  mean  3year	|
|	4	|	1year	|	mean	|	[P/B]  mean  1year	|
|	4	|	15year	|	cagr	|	[P/B]  cagr  15year	|
|	4	|	5year	|	cagr	|	[P/B]  cagr  5year	|
|	4	|	7year	|	cagr	|	[P/B]  cagr  7year	|
|	4	|	10year	|	cagr	|	[P/B]  cagr  10year	|
|	4	|	3year	|	cagr	|	[P/B]  cagr  3year	|
|	4	|	1year	|	cagr	|	[P/B]  cagr  1year	|
|	40	|	15year	|	high	|	[Debt to Equity]  high  15year	|
|	40	|	5year	|	high	|	[Debt to Equity]  high  5year	|
|	40	|	7year	|	high	|	[Debt to Equity]  high  7year	|
|	40	|	10year	|	high	|	[Debt to Equity]  high  10year	|
|	40	|	3year	|	high	|	[Debt to Equity]  high  3year	|
|	40	|	1year	|	high	|	[Debt to Equity]  high  1year	|
|	40	|	last	|	latest	|	[Debt to Equity]  latest	|
|	40	|	15year	|	low	|	[Debt to Equity]  low  15year	|
|	40	|	5year	|	low	|	[Debt to Equity]  low  5year	|
|	40	|	7year	|	low	|	[Debt to Equity]  low  7year	|
|	40	|	10year	|	low	|	[Debt to Equity]  low  10year	|
|	40	|	3year	|	low	|	[Debt to Equity]  low  3year	|
|	40	|	1year	|	low	|	[Debt to Equity]  low  1year	|
|	40	|	15year	|	mean	|	[Debt to Equity]  mean  15year	|
|	40	|	5year	|	mean	|	[Debt to Equity]  mean  5year	|
|	40	|	7year	|	mean	|	[Debt to Equity]  mean  7year	|
|	40	|	10year	|	mean	|	[Debt to Equity]  mean  10year	|
|	40	|	3year	|	mean	|	[Debt to Equity]  mean  3year	|
|	40	|	1year	|	mean	|	[Debt to Equity]  mean  1year	|
|	40	|	15year	|	cagr	|	[Debt to Equity]  cagr  15year	|
|	40	|	5year	|	cagr	|	[Debt to Equity]  cagr  5year	|
|	40	|	7year	|	cagr	|	[Debt to Equity]  cagr  7year	|
|	40	|	10year	|	cagr	|	[Debt to Equity]  cagr  10year	|
|	40	|	3year	|	cagr	|	[Debt to Equity]  cagr  3year	|
|	40	|	1year	|	cagr	|	[Debt to Equity]  cagr  1year	|
|	41	|	15year	|	high	|	[Net Debt %]  high  15year	|
|	41	|	5year	|	high	|	[Net Debt %]  high  5year	|
|	41	|	7year	|	high	|	[Net Debt %]  high  7year	|
|	41	|	10year	|	high	|	[Net Debt %]  high  10year	|
|	41	|	3year	|	high	|	[Net Debt %]  high  3year	|
|	41	|	1year	|	high	|	[Net Debt %]  high  1year	|
|	41	|	last	|	latest	|	[Net Debt %]  latest	|
|	41	|	15year	|	low	|	[Net Debt %]  low  15year	|
|	41	|	5year	|	low	|	[Net Debt %]  low  5year	|
|	41	|	7year	|	low	|	[Net Debt %]  low  7year	|
|	41	|	10year	|	low	|	[Net Debt %]  low  10year	|
|	41	|	3year	|	low	|	[Net Debt %]  low  3year	|
|	41	|	1year	|	low	|	[Net Debt %]  low  1year	|
|	41	|	15year	|	mean	|	[Net Debt %]  mean  15year	|
|	41	|	5year	|	mean	|	[Net Debt %]  mean  5year	|
|	41	|	7year	|	mean	|	[Net Debt %]  mean  7year	|
|	41	|	10year	|	mean	|	[Net Debt %]  mean  10year	|
|	41	|	3year	|	mean	|	[Net Debt %]  mean  3year	|
|	41	|	1year	|	mean	|	[Net Debt %]  mean  1year	|
|	41	|	15year	|	cagr	|	[Net Debt %]  cagr  15year	|
|	41	|	5year	|	cagr	|	[Net Debt %]  cagr  5year	|
|	41	|	7year	|	cagr	|	[Net Debt %]  cagr  7year	|
|	41	|	10year	|	cagr	|	[Net Debt %]  cagr  10year	|
|	41	|	3year	|	cagr	|	[Net Debt %]  cagr  3year	|
|	41	|	1year	|	cagr	|	[Net Debt %]  cagr  1year	|
|	42	|	15year	|	high	|	[Net Debt / EBITDA]  high  15year	|
|	42	|	5year	|	high	|	[Net Debt / EBITDA]  high  5year	|
|	42	|	7year	|	high	|	[Net Debt / EBITDA]  high  7year	|
|	42	|	10year	|	high	|	[Net Debt / EBITDA]  high  10year	|
|	42	|	3year	|	high	|	[Net Debt / EBITDA]  high  3year	|
|	42	|	1year	|	high	|	[Net Debt / EBITDA]  high  1year	|
|	42	|	last	|	latest	|	[Net Debt / EBITDA]  latest	|
|	42	|	15year	|	low	|	[Net Debt / EBITDA]  low  15year	|
|	42	|	5year	|	low	|	[Net Debt / EBITDA]  low  5year	|
|	42	|	7year	|	low	|	[Net Debt / EBITDA]  low  7year	|
|	42	|	10year	|	low	|	[Net Debt / EBITDA]  low  10year	|
|	42	|	3year	|	low	|	[Net Debt / EBITDA]  low  3year	|
|	42	|	1year	|	low	|	[Net Debt / EBITDA]  low  1year	|
|	42	|	15year	|	mean	|	[Net Debt / EBITDA]  mean  15year	|
|	42	|	5year	|	mean	|	[Net Debt / EBITDA]  mean  5year	|
|	42	|	7year	|	mean	|	[Net Debt / EBITDA]  mean  7year	|
|	42	|	10year	|	mean	|	[Net Debt / EBITDA]  mean  10year	|
|	42	|	3year	|	mean	|	[Net Debt / EBITDA]  mean  3year	|
|	42	|	1year	|	mean	|	[Net Debt / EBITDA]  mean  1year	|
|	42	|	15year	|	cagr	|	[Net Debt / EBITDA]  cagr  15year	|
|	42	|	5year	|	cagr	|	[Net Debt / EBITDA]  cagr  5year	|
|	42	|	7year	|	cagr	|	[Net Debt / EBITDA]  cagr  7year	|
|	42	|	10year	|	cagr	|	[Net Debt / EBITDA]  cagr  10year	|
|	42	|	3year	|	cagr	|	[Net Debt / EBITDA]  cagr  3year	|
|	42	|	1year	|	cagr	|	[Net Debt / EBITDA]  cagr  1year	|
|	44	|	15year	|	high	|	[Current ratio]  high  15year	|
|	44	|	5year	|	high	|	[Current ratio]  high  5year	|
|	44	|	7year	|	high	|	[Current ratio]  high  7year	|
|	44	|	10year	|	high	|	[Current ratio]  high  10year	|
|	44	|	3year	|	high	|	[Current ratio]  high  3year	|
|	44	|	1year	|	high	|	[Current ratio]  high  1year	|
|	44	|	last	|	latest	|	[Current ratio]  latest	|
|	44	|	15year	|	low	|	[Current ratio]  low  15year	|
|	44	|	5year	|	low	|	[Current ratio]  low  5year	|
|	44	|	7year	|	low	|	[Current ratio]  low  7year	|
|	44	|	10year	|	low	|	[Current ratio]  low  10year	|
|	44	|	3year	|	low	|	[Current ratio]  low  3year	|
|	44	|	1year	|	low	|	[Current ratio]  low  1year	|
|	44	|	15year	|	mean	|	[Current ratio]  mean  15year	|
|	44	|	5year	|	mean	|	[Current ratio]  mean  5year	|
|	44	|	7year	|	mean	|	[Current ratio]  mean  7year	|
|	44	|	10year	|	mean	|	[Current ratio]  mean  10year	|
|	44	|	3year	|	mean	|	[Current ratio]  mean  3year	|
|	44	|	1year	|	mean	|	[Current ratio]  mean  1year	|
|	44	|	15year	|	cagr	|	[Current ratio]  cagr  15year	|
|	44	|	5year	|	cagr	|	[Current ratio]  cagr  5year	|
|	44	|	7year	|	cagr	|	[Current ratio]  cagr  7year	|
|	44	|	10year	|	cagr	|	[Current ratio]  cagr  10year	|
|	44	|	3year	|	cagr	|	[Current ratio]  cagr  3year	|
|	44	|	1year	|	cagr	|	[Current ratio]  cagr  1year	|
|	45	|	15year	|	high	|	[W.Cap/N.C.liab.]  high  15year	|
|	45	|	5year	|	high	|	[W.Cap/N.C.liab.]  high  5year	|
|	45	|	7year	|	high	|	[W.Cap/N.C.liab.]  high  7year	|
|	45	|	10year	|	high	|	[W.Cap/N.C.liab.]  high  10year	|
|	45	|	3year	|	high	|	[W.Cap/N.C.liab.]  high  3year	|
|	45	|	1year	|	high	|	[W.Cap/N.C.liab.]  high  1year	|
|	45	|	last	|	latest	|	[W.Cap/N.C.liab.]  latest	|
|	45	|	15year	|	low	|	[W.Cap/N.C.liab.]  low  15year	|
|	45	|	5year	|	low	|	[W.Cap/N.C.liab.]  low  5year	|
|	45	|	7year	|	low	|	[W.Cap/N.C.liab.]  low  7year	|
|	45	|	10year	|	low	|	[W.Cap/N.C.liab.]  low  10year	|
|	45	|	3year	|	low	|	[W.Cap/N.C.liab.]  low  3year	|
|	45	|	1year	|	low	|	[W.Cap/N.C.liab.]  low  1year	|
|	45	|	15year	|	mean	|	[W.Cap/N.C.liab.]  mean  15year	|
|	45	|	5year	|	mean	|	[W.Cap/N.C.liab.]  mean  5year	|
|	45	|	7year	|	mean	|	[W.Cap/N.C.liab.]  mean  7year	|
|	45	|	10year	|	mean	|	[W.Cap/N.C.liab.]  mean  10year	|
|	45	|	3year	|	mean	|	[W.Cap/N.C.liab.]  mean  3year	|
|	45	|	1year	|	mean	|	[W.Cap/N.C.liab.]  mean  1year	|
|	45	|	15year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  15year	|
|	45	|	5year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  5year	|
|	45	|	7year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  7year	|
|	45	|	10year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  10year	|
|	45	|	3year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  3year	|
|	45	|	1year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  1year	|
|	46	|	15year	|	high	|	[Cash-%]  high  15year	|
|	46	|	5year	|	high	|	[Cash-%]  high  5year	|
|	46	|	7year	|	high	|	[Cash-%]  high  7year	|
|	46	|	10year	|	high	|	[Cash-%]  high  10year	|
|	46	|	3year	|	high	|	[Cash-%]  high  3year	|
|	46	|	1year	|	high	|	[Cash-%]  high  1year	|
|	46	|	last	|	latest	|	[Cash-%]  latest	|
|	46	|	15year	|	low	|	[Cash-%]  low  15year	|
|	46	|	5year	|	low	|	[Cash-%]  low  5year	|
|	46	|	7year	|	low	|	[Cash-%]  low  7year	|
|	46	|	10year	|	low	|	[Cash-%]  low  10year	|
|	46	|	3year	|	low	|	[Cash-%]  low  3year	|
|	46	|	1year	|	low	|	[Cash-%]  low  1year	|
|	46	|	15year	|	mean	|	[Cash-%]  mean  15year	|
|	46	|	5year	|	mean	|	[Cash-%]  mean  5year	|
|	46	|	7year	|	mean	|	[Cash-%]  mean  7year	|
|	46	|	10year	|	mean	|	[Cash-%]  mean  10year	|
|	46	|	3year	|	mean	|	[Cash-%]  mean  3year	|
|	46	|	1year	|	mean	|	[Cash-%]  mean  1year	|
|	46	|	15year	|	cagr	|	[Cash-%]  cagr  15year	|
|	46	|	5year	|	cagr	|	[Cash-%]  cagr  5year	|
|	46	|	7year	|	cagr	|	[Cash-%]  cagr  7year	|
|	46	|	10year	|	cagr	|	[Cash-%]  cagr  10year	|
|	46	|	3year	|	cagr	|	[Cash-%]  cagr  3year	|
|	46	|	1year	|	cagr	|	[Cash-%]  cagr  1year	|
|	49	|	15year	|	high	|	[Enterprise Value]  high  15year	|
|	49	|	5year	|	high	|	[Enterprise Value]  high  5year	|
|	49	|	7year	|	high	|	[Enterprise Value]  high  7year	|
|	49	|	10year	|	high	|	[Enterprise Value]  high  10year	|
|	49	|	3year	|	high	|	[Enterprise Value]  high  3year	|
|	49	|	1year	|	high	|	[Enterprise Value]  high  1year	|
|	49	|	last	|	latest	|	[Enterprise Value]  latest	|
|	49	|	15year	|	low	|	[Enterprise Value]  low  15year	|
|	49	|	5year	|	low	|	[Enterprise Value]  low  5year	|
|	49	|	7year	|	low	|	[Enterprise Value]  low  7year	|
|	49	|	10year	|	low	|	[Enterprise Value]  low  10year	|
|	49	|	3year	|	low	|	[Enterprise Value]  low  3year	|
|	49	|	1year	|	low	|	[Enterprise Value]  low  1year	|
|	49	|	15year	|	mean	|	[Enterprise Value]  mean  15year	|
|	49	|	5year	|	mean	|	[Enterprise Value]  mean  5year	|
|	49	|	7year	|	mean	|	[Enterprise Value]  mean  7year	|
|	49	|	10year	|	mean	|	[Enterprise Value]  mean  10year	|
|	49	|	3year	|	mean	|	[Enterprise Value]  mean  3year	|
|	49	|	1year	|	mean	|	[Enterprise Value]  mean  1year	|
|	49	|	15year	|	cagr	|	[Enterprise Value]  cagr  15year	|
|	49	|	5year	|	cagr	|	[Enterprise Value]  cagr  5year	|
|	49	|	7year	|	cagr	|	[Enterprise Value]  cagr  7year	|
|	49	|	10year	|	cagr	|	[Enterprise Value]  cagr  10year	|
|	49	|	3year	|	cagr	|	[Enterprise Value]  cagr  3year	|
|	49	|	1year	|	cagr	|	[Enterprise Value]  cagr  1year	|
|	5	|	15year	|	high	|	[Revenue/share]  high  15year	|
|	5	|	5year	|	high	|	[Revenue/share]  high  5year	|
|	5	|	7year	|	high	|	[Revenue/share]  high  7year	|
|	5	|	10year	|	high	|	[Revenue/share]  high  10year	|
|	5	|	3year	|	high	|	[Revenue/share]  high  3year	|
|	5	|	1year	|	high	|	[Revenue/share]  high  1year	|
|	5	|	last	|	latest	|	[Revenue/share]  latest	|
|	5	|	15year	|	low	|	[Revenue/share]  low  15year	|
|	5	|	5year	|	low	|	[Revenue/share]  low  5year	|
|	5	|	7year	|	low	|	[Revenue/share]  low  7year	|
|	5	|	10year	|	low	|	[Revenue/share]  low  10year	|
|	5	|	3year	|	low	|	[Revenue/share]  low  3year	|
|	5	|	1year	|	low	|	[Revenue/share]  low  1year	|
|	5	|	15year	|	mean	|	[Revenue/share]  mean  15year	|
|	5	|	5year	|	mean	|	[Revenue/share]  mean  5year	|
|	5	|	7year	|	mean	|	[Revenue/share]  mean  7year	|
|	5	|	10year	|	mean	|	[Revenue/share]  mean  10year	|
|	5	|	3year	|	mean	|	[Revenue/share]  mean  3year	|
|	5	|	1year	|	mean	|	[Revenue/share]  mean  1year	|
|	5	|	15year	|	sum	|	[Revenue/share]  sum  15year	|
|	5	|	5year	|	sum	|	[Revenue/share]  sum  5year	|
|	5	|	7year	|	sum	|	[Revenue/share]  sum  7year	|
|	5	|	10year	|	sum	|	[Revenue/share]  sum  10year	|
|	5	|	3year	|	sum	|	[Revenue/share]  sum  3year	|
|	5	|	1year	|	sum	|	[Revenue/share]  sum  1year	|
|	5	|	15year	|	cagr	|	[Revenue/share]  cagr  15year	|
|	5	|	5year	|	cagr	|	[Revenue/share]  cagr  5year	|
|	5	|	7year	|	cagr	|	[Revenue/share]  cagr  7year	|
|	5	|	10year	|	cagr	|	[Revenue/share]  cagr  10year	|
|	5	|	3year	|	cagr	|	[Revenue/share]  cagr  3year	|
|	5	|	1year	|	cagr	|	[Revenue/share]  cagr  1year	|
|	50	|	15year	|	high	|	[Market Cap]  high  15year	|
|	50	|	5year	|	high	|	[Market Cap]  high  5year	|
|	50	|	7year	|	high	|	[Market Cap]  high  7year	|
|	50	|	10year	|	high	|	[Market Cap]  high  10year	|
|	50	|	3year	|	high	|	[Market Cap]  high  3year	|
|	50	|	1year	|	high	|	[Market Cap]  high  1year	|
|	50	|	last	|	latest	|	[Market Cap]  latest	|
|	50	|	15year	|	low	|	[Market Cap]  low  15year	|
|	50	|	5year	|	low	|	[Market Cap]  low  5year	|
|	50	|	7year	|	low	|	[Market Cap]  low  7year	|
|	50	|	10year	|	low	|	[Market Cap]  low  10year	|
|	50	|	3year	|	low	|	[Market Cap]  low  3year	|
|	50	|	1year	|	low	|	[Market Cap]  low  1year	|
|	50	|	15year	|	mean	|	[Market Cap]  mean  15year	|
|	50	|	5year	|	mean	|	[Market Cap]  mean  5year	|
|	50	|	7year	|	mean	|	[Market Cap]  mean  7year	|
|	50	|	10year	|	mean	|	[Market Cap]  mean  10year	|
|	50	|	3year	|	mean	|	[Market Cap]  mean  3year	|
|	50	|	1year	|	mean	|	[Market Cap]  mean  1year	|
|	50	|	15year	|	cagr	|	[Market Cap]  cagr  15year	|
|	50	|	5year	|	cagr	|	[Market Cap]  cagr  5year	|
|	50	|	7year	|	cagr	|	[Market Cap]  cagr  7year	|
|	50	|	10year	|	cagr	|	[Market Cap]  cagr  10year	|
|	50	|	3year	|	cagr	|	[Market Cap]  cagr  3year	|
|	50	|	1year	|	cagr	|	[Market Cap]  cagr  1year	|
|	51	|	15year	|	high	|	[OCF margin]  high  15year	|
|	51	|	5year	|	high	|	[OCF margin]  high  5year	|
|	51	|	7year	|	high	|	[OCF margin]  high  7year	|
|	51	|	10year	|	high	|	[OCF margin]  high  10year	|
|	51	|	3year	|	high	|	[OCF margin]  high  3year	|
|	51	|	1year	|	high	|	[OCF margin]  high  1year	|
|	51	|	last	|	latest	|	[OCF margin]  latest	|
|	51	|	15year	|	low	|	[OCF margin]  low  15year	|
|	51	|	5year	|	low	|	[OCF margin]  low  5year	|
|	51	|	7year	|	low	|	[OCF margin]  low  7year	|
|	51	|	10year	|	low	|	[OCF margin]  low  10year	|
|	51	|	3year	|	low	|	[OCF margin]  low  3year	|
|	51	|	1year	|	low	|	[OCF margin]  low  1year	|
|	51	|	15year	|	mean	|	[OCF margin]  mean  15year	|
|	51	|	5year	|	mean	|	[OCF margin]  mean  5year	|
|	51	|	7year	|	mean	|	[OCF margin]  mean  7year	|
|	51	|	10year	|	mean	|	[OCF margin]  mean  10year	|
|	51	|	3year	|	mean	|	[OCF margin]  mean  3year	|
|	51	|	1year	|	mean	|	[OCF margin]  mean  1year	|
|	51	|	15year	|	cagr	|	[OCF margin]  cagr  15year	|
|	51	|	5year	|	cagr	|	[OCF margin]  cagr  5year	|
|	51	|	7year	|	cagr	|	[OCF margin]  cagr  7year	|
|	51	|	10year	|	cagr	|	[OCF margin]  cagr  10year	|
|	51	|	3year	|	cagr	|	[OCF margin]  cagr  3year	|
|	51	|	1year	|	cagr	|	[OCF margin]  cagr  1year	|
|	53	|	15year	|	high	|	[Revenue]  high  15year	|
|	53	|	5year	|	high	|	[Revenue]  high  5year	|
|	53	|	7year	|	high	|	[Revenue]  high  7year	|
|	53	|	10year	|	high	|	[Revenue]  high  10year	|
|	53	|	3year	|	high	|	[Revenue]  high  3year	|
|	53	|	1year	|	high	|	[Revenue]  high  1year	|
|	53	|	15year	|	low	|	[Revenue]  low  15year	|
|	53	|	5year	|	low	|	[Revenue]  low  5year	|
|	53	|	7year	|	low	|	[Revenue]  low  7year	|
|	53	|	10year	|	low	|	[Revenue]  low  10year	|
|	53	|	3year	|	low	|	[Revenue]  low  3year	|
|	53	|	1year	|	low	|	[Revenue]  low  1year	|
|	53	|	last	|	latest	|	[Revenue]  latest	|
|	53	|	15year	|	mean	|	[Revenue]  mean  15year	|
|	53	|	5year	|	mean	|	[Revenue]  mean  5year	|
|	53	|	7year	|	mean	|	[Revenue]  mean  7year	|
|	53	|	10year	|	mean	|	[Revenue]  mean  10year	|
|	53	|	3year	|	mean	|	[Revenue]  mean  3year	|
|	53	|	1year	|	mean	|	[Revenue]  mean  1year	|
|	53	|	15year	|	sum	|	[Revenue]  sum  15year	|
|	53	|	5year	|	sum	|	[Revenue]  sum  5year	|
|	53	|	7year	|	sum	|	[Revenue]  sum  7year	|
|	53	|	10year	|	sum	|	[Revenue]  sum  10year	|
|	53	|	3year	|	sum	|	[Revenue]  sum  3year	|
|	53	|	1year	|	sum	|	[Revenue]  sum  1year	|
|	53	|	15year	|	cagr	|	[Revenue]  cagr  15year	|
|	53	|	5year	|	cagr	|	[Revenue]  cagr  5year	|
|	53	|	7year	|	cagr	|	[Revenue]  cagr  7year	|
|	53	|	10year	|	cagr	|	[Revenue]  cagr  10year	|
|	53	|	3year	|	cagr	|	[Revenue]  cagr  3year	|
|	53	|	1year	|	cagr	|	[Revenue]  cagr  1year	|
|	53	|	last	|	psh	|	[Revenue]  psh	|
|	54	|	15year	|	high	|	[EBITDA]  high  15year	|
|	54	|	5year	|	high	|	[EBITDA]  high  5year	|
|	54	|	7year	|	high	|	[EBITDA]  high  7year	|
|	54	|	10year	|	high	|	[EBITDA]  high  10year	|
|	54	|	3year	|	high	|	[EBITDA]  high  3year	|
|	54	|	1year	|	high	|	[EBITDA]  high  1year	|
|	54	|	15year	|	low	|	[EBITDA]  low  15year	|
|	54	|	5year	|	low	|	[EBITDA]  low  5year	|
|	54	|	7year	|	low	|	[EBITDA]  low  7year	|
|	54	|	10year	|	low	|	[EBITDA]  low  10year	|
|	54	|	3year	|	low	|	[EBITDA]  low  3year	|
|	54	|	1year	|	low	|	[EBITDA]  low  1year	|
|	54	|	last	|	latest	|	[EBITDA]  latest	|
|	54	|	last	|	quarter	|	[EBITDA]  quarter	|
|	54	|	15year	|	mean	|	[EBITDA]  mean  15year	|
|	54	|	5year	|	mean	|	[EBITDA]  mean  5year	|
|	54	|	7year	|	mean	|	[EBITDA]  mean  7year	|
|	54	|	10year	|	mean	|	[EBITDA]  mean  10year	|
|	54	|	3year	|	mean	|	[EBITDA]  mean  3year	|
|	54	|	1year	|	mean	|	[EBITDA]  mean  1year	|
|	54	|	15year	|	sum	|	[EBITDA]  sum  15year	|
|	54	|	5year	|	sum	|	[EBITDA]  sum  5year	|
|	54	|	7year	|	sum	|	[EBITDA]  sum  7year	|
|	54	|	10year	|	sum	|	[EBITDA]  sum  10year	|
|	54	|	3year	|	sum	|	[EBITDA]  sum  3year	|
|	54	|	1year	|	sum	|	[EBITDA]  sum  1year	|
|	54	|	15year	|	cagr	|	[EBITDA]  cagr  15year	|
|	54	|	5year	|	cagr	|	[EBITDA]  cagr  5year	|
|	54	|	7year	|	cagr	|	[EBITDA]  cagr  7year	|
|	54	|	10year	|	cagr	|	[EBITDA]  cagr  10year	|
|	54	|	3year	|	cagr	|	[EBITDA]  cagr  3year	|
|	54	|	1year	|	cagr	|	[EBITDA]  cagr  1year	|
|	54	|	last	|	psh	|	[EBITDA]  psh	|
|	55	|	15year	|	high	|	[EBIT Operating income]  high  15year	|
|	55	|	5year	|	high	|	[EBIT Operating income]  high  5year	|
|	55	|	7year	|	high	|	[EBIT Operating income]  high  7year	|
|	55	|	10year	|	high	|	[EBIT Operating income]  high  10year	|
|	55	|	3year	|	high	|	[EBIT Operating income]  high  3year	|
|	55	|	1year	|	high	|	[EBIT Operating income]  high  1year	|
|	55	|	15year	|	low	|	[EBIT Operating income]  low  15year	|
|	55	|	5year	|	low	|	[EBIT Operating income]  low  5year	|
|	55	|	7year	|	low	|	[EBIT Operating income]  low  7year	|
|	55	|	10year	|	low	|	[EBIT Operating income]  low  10year	|
|	55	|	3year	|	low	|	[EBIT Operating income]  low  3year	|
|	55	|	1year	|	low	|	[EBIT Operating income]  low  1year	|
|	55	|	last	|	latest	|	[EBIT Operating income]  latest	|
|	55	|	last	|	quarter	|	[EBIT Operating income]  quarter	|
|	55	|	15year	|	mean	|	[EBIT Operating income]  mean  15year	|
|	55	|	5year	|	mean	|	[EBIT Operating income]  mean  5year	|
|	55	|	7year	|	mean	|	[EBIT Operating income]  mean  7year	|
|	55	|	10year	|	mean	|	[EBIT Operating income]  mean  10year	|
|	55	|	3year	|	mean	|	[EBIT Operating income]  mean  3year	|
|	55	|	1year	|	mean	|	[EBIT Operating income]  mean  1year	|
|	55	|	15year	|	sum	|	[EBIT Operating income]  sum  15year	|
|	55	|	5year	|	sum	|	[EBIT Operating income]  sum  5year	|
|	55	|	7year	|	sum	|	[EBIT Operating income]  sum  7year	|
|	55	|	10year	|	sum	|	[EBIT Operating income]  sum  10year	|
|	55	|	3year	|	sum	|	[EBIT Operating income]  sum  3year	|
|	55	|	1year	|	sum	|	[EBIT Operating income]  sum  1year	|
|	55	|	15year	|	cagr	|	[EBIT Operating income]  cagr  15year	|
|	55	|	5year	|	cagr	|	[EBIT Operating income]  cagr  5year	|
|	55	|	7year	|	cagr	|	[EBIT Operating income]  cagr  7year	|
|	55	|	10year	|	cagr	|	[EBIT Operating income]  cagr  10year	|
|	55	|	3year	|	cagr	|	[EBIT Operating income]  cagr  3year	|
|	55	|	1year	|	cagr	|	[EBIT Operating income]  cagr  1year	|
|	55	|	last	|	psh	|	[EBIT Operating income]  psh	|
|	56	|	15year	|	high	|	[Earnings Earnings]  high  15year	|
|	56	|	5year	|	high	|	[Earnings Earnings]  high  5year	|
|	56	|	7year	|	high	|	[Earnings Earnings]  high  7year	|
|	56	|	10year	|	high	|	[Earnings Earnings]  high  10year	|
|	56	|	3year	|	high	|	[Earnings Earnings]  high  3year	|
|	56	|	1year	|	high	|	[Earnings Earnings]  high  1year	|
|	56	|	15year	|	low	|	[Earnings Earnings]  low  15year	|
|	56	|	5year	|	low	|	[Earnings]  low  5year	|
|	56	|	7year	|	low	|	[Earnings]  low  7year	|
|	56	|	10year	|	low	|	[Earnings]  low  10year	|
|	56	|	3year	|	low	|	[Earnings]  low  3year	|
|	56	|	1year	|	low	|	[Earnings]  low  1year	|
|	56	|	last	|	latest	|	[Earnings]  latest	|
|	56	|	15year	|	mean	|	[Earnings]  mean  15year	|
|	56	|	5year	|	mean	|	[Earnings]  mean  5year	|
|	56	|	7year	|	mean	|	[Earnings]  mean  7year	|
|	56	|	10year	|	mean	|	[Earnings]  mean  10year	|
|	56	|	3year	|	mean	|	[Earnings]  mean  3year	|
|	56	|	1year	|	mean	|	[Earnings]  mean  1year	|
|	56	|	15year	|	sum	|	[Earnings]  sum  15year	|
|	56	|	5year	|	sum	|	[Earnings]  sum  5year	|
|	56	|	7year	|	sum	|	[Earnings]  sum  7year	|
|	56	|	10year	|	sum	|	[Earnings]  sum  10year	|
|	56	|	3year	|	sum	|	[Earnings]  sum  3year	|
|	56	|	1year	|	sum	|	[Earnings]  sum  1year	|
|	56	|	15year	|	cagr	|	[Earnings]  cagr  15year	|
|	56	|	5year	|	cagr	|	[Earnings]  cagr  5year	|
|	56	|	7year	|	cagr	|	[Earnings]  cagr  7year	|
|	56	|	10year	|	cagr	|	[Earnings]  cagr  10year	|
|	56	|	3year	|	cagr	|	[Earnings]  cagr  3year	|
|	56	|	1year	|	cagr	|	[Earnings]  cagr  1year	|
|	56	|	last	|	psh	|	[Earnings]  psh	|
|	57	|	15year	|	high	|	[Total Assets]  high  15year	|
|	57	|	5year	|	high	|	[Total Assets]  high  5year	|
|	57	|	7year	|	high	|	[Total Assets]  high  7year	|
|	57	|	10year	|	high	|	[Total Assets]  high  10year	|
|	57	|	3year	|	high	|	[Total Assets]  high  3year	|
|	57	|	1year	|	high	|	[Total Assets]  high  1year	|
|	57	|	15year	|	low	|	[Total Assets]  low  15year	|
|	57	|	5year	|	low	|	[Total Assets]  low  5year	|
|	57	|	7year	|	low	|	[Total Assets]  low  7year	|
|	57	|	10year	|	low	|	[Total Assets]  low  10year	|
|	57	|	3year	|	low	|	[Total Assets]  low  3year	|
|	57	|	1year	|	low	|	[Total Assets]  low  1year	|
|	57	|	last	|	latest	|	[Total Assets]  latest	|
|	57	|	15year	|	mean	|	[Total Assets]  mean  15year	|
|	57	|	5year	|	mean	|	[Total Assets]  mean  5year	|
|	57	|	7year	|	mean	|	[Total Assets]  mean  7year	|
|	57	|	10year	|	mean	|	[Total Assets]  mean  10year	|
|	57	|	3year	|	mean	|	[Total Assets]  mean  3year	|
|	57	|	1year	|	mean	|	[Total Assets]  mean  1year	|
|	57	|	15year	|	sum	|	[Total Assets]  sum  15year	|
|	57	|	5year	|	sum	|	[Total Assets]  sum  5year	|
|	57	|	7year	|	sum	|	[Total Assets]  sum  7year	|
|	57	|	10year	|	sum	|	[Total Assets]  sum  10year	|
|	57	|	3year	|	sum	|	[Total Assets]  sum  3year	|
|	57	|	1year	|	sum	|	[Total Assets]  sum  1year	|
|	57	|	15year	|	cagr	|	[Total Assets]  cagr  15year	|
|	57	|	5year	|	cagr	|	[Total Assets]  cagr  5year	|
|	57	|	7year	|	cagr	|	[Total Assets]  cagr  7year	|
|	57	|	10year	|	cagr	|	[Total Assets]  cagr  10year	|
|	57	|	3year	|	cagr	|	[Total Assets]  cagr  3year	|
|	57	|	1year	|	cagr	|	[Total Assets]  cagr  1year	|
|	57	|	last	|	psh	|	[Total Assets]  psh	|
|	58	|	15year	|	high	|	[Total Equity ]  high  15year	|
|	58	|	5year	|	high	|	[Total Equity ]  high  5year	|
|	58	|	7year	|	high	|	[Total Equity ]  high  7year	|
|	58	|	10year	|	high	|	[Total Equity ]  high  10year	|
|	58	|	3year	|	high	|	[Total Equity ]  high  3year	|
|	58	|	1year	|	high	|	[Total Equity ]  high  1year	|
|	58	|	15year	|	low	|	[Total Equity ]  low  15year	|
|	58	|	5year	|	low	|	[Total Equity ]  low  5year	|
|	58	|	7year	|	low	|	[Total Equity ]  low  7year	|
|	58	|	10year	|	low	|	[Total Equity ]  low  10year	|
|	58	|	3year	|	low	|	[Total Equity ]  low  3year	|
|	58	|	1year	|	low	|	[Total Equity ]  low  1year	|
|	58	|	last	|	latest	|	[Total Equity ]  latest	|
|	58	|	15year	|	mean	|	[Total Equity ]  mean  15year	|
|	58	|	5year	|	mean	|	[Total Equity ]  mean  5year	|
|	58	|	7year	|	mean	|	[Total Equity ]  mean  7year	|
|	58	|	10year	|	mean	|	[Total Equity ]  mean  10year	|
|	58	|	3year	|	mean	|	[Total Equity ]  mean  3year	|
|	58	|	1year	|	mean	|	[Total Equity ]  mean  1year	|
|	58	|	15year	|	sum	|	[Total Equity ]  sum  15year	|
|	58	|	5year	|	sum	|	[Total Equity ]  sum  5year	|
|	58	|	7year	|	sum	|	[Total Equity ]  sum  7year	|
|	58	|	10year	|	sum	|	[Total Equity ]  sum  10year	|
|	58	|	3year	|	sum	|	[Total Equity ]  sum  3year	|
|	58	|	1year	|	sum	|	[Total Equity ]  sum  1year	|
|	58	|	15year	|	cagr	|	[Total Equity ]  cagr  15year	|
|	58	|	5year	|	cagr	|	[Total Equity ]  cagr  5year	|
|	58	|	7year	|	cagr	|	[Total Equity ]  cagr  7year	|
|	58	|	10year	|	cagr	|	[Total Equity ]  cagr  10year	|
|	58	|	3year	|	cagr	|	[Total Equity ]  cagr  3year	|
|	58	|	1year	|	cagr	|	[Total Equity ]  cagr  1year	|
|	58	|	last	|	psh	|	[Total Equity ]  psh	|
|	6	|	15year	|	high	|	[Earnings/share]  high  15year	|
|	6	|	5year	|	high	|	[Earnings/share]  high  5year	|
|	6	|	7year	|	high	|	[Earnings/share]  high  7year	|
|	6	|	10year	|	high	|	[Earnings/share]  high  10year	|
|	6	|	3year	|	high	|	[Earnings/share]  high  3year	|
|	6	|	1year	|	high	|	[Earnings/share]  high  1year	|
|	6	|	last	|	latest	|	[Earnings/share]  latest	|
|	6	|	15year	|	low	|	[Earnings/share]  low  15year	|
|	6	|	5year	|	low	|	[Earnings/share]  low  5year	|
|	6	|	7year	|	low	|	[Earnings/share]  low  7year	|
|	6	|	10year	|	low	|	[Earnings/share]  low  10year	|
|	6	|	3year	|	low	|	[Earnings/share]  low  3year	|
|	6	|	1year	|	low	|	[Earnings/share]  low  1year	|
|	6	|	15year	|	mean	|	[Earnings/share]  mean  15year	|
|	6	|	5year	|	mean	|	[Earnings/share]  mean  5year	|
|	6	|	7year	|	mean	|	[Earnings/share]  mean  7year	|
|	6	|	10year	|	mean	|	[Earnings/share]  mean  10year	|
|	6	|	3year	|	mean	|	[Earnings/share]  mean  3year	|
|	6	|	1year	|	mean	|	[Earnings/share]  mean  1year	|
|	6	|	15year	|	sum	|	[Earnings/share]  sum  15year	|
|	6	|	5year	|	sum	|	[Earnings/share]  sum  5year	|
|	6	|	7year	|	sum	|	[Earnings/share]  sum  7year	|
|	6	|	10year	|	sum	|	[Earnings/share]  sum  10year	|
|	6	|	3year	|	sum	|	[Earnings/share]  sum  3year	|
|	6	|	1year	|	sum	|	[Earnings/share]  sum  1year	|
|	6	|	15year	|	cagr	|	[Earnings/share]  cagr  15year	|
|	6	|	5year	|	cagr	|	[Earnings/share]  cagr  5year	|
|	6	|	7year	|	cagr	|	[Earnings/share]  cagr  7year	|
|	6	|	10year	|	cagr	|	[Earnings/share]  cagr  10year	|
|	6	|	3year	|	cagr	|	[Earnings/share]  cagr  3year	|
|	6	|	1year	|	cagr	|	[Earnings/share]  cagr  1year	|
|	60	|	15year	|	high	|	[Net Debt]  high  15year	|
|	60	|	5year	|	high	|	[Net Debt]  high  5year	|
|	60	|	7year	|	high	|	[Net Debt]  high  7year	|
|	60	|	10year	|	high	|	[Net Debt]  high  10year	|
|	60	|	3year	|	high	|	[Net Debt]  high  3year	|
|	60	|	1year	|	high	|	[Net Debt]  high  1year	|
|	60	|	15year	|	low	|	[Net Debt]  low  15year	|
|	60	|	5year	|	low	|	[Net Debt]  low  5year	|
|	60	|	7year	|	low	|	[Net Debt]  low  7year	|
|	60	|	10year	|	low	|	[Net Debt]  low  10year	|
|	60	|	3year	|	low	|	[Net Debt]  low  3year	|
|	60	|	1year	|	low	|	[Net Debt]  low  1year	|
|	60	|	last	|	latest	|	[Net Debt]  latest	|
|	60	|	last	|	quarter	|	[Net Debt]  quarter	|
|	60	|	15year	|	mean	|	[Net Debt]  mean  15year	|
|	60	|	5year	|	mean	|	[Net Debt]  mean  5year	|
|	60	|	7year	|	mean	|	[Net Debt]  mean  7year	|
|	60	|	10year	|	mean	|	[Net Debt]  mean  10year	|
|	60	|	3year	|	mean	|	[Net Debt]  mean  3year	|
|	60	|	1year	|	mean	|	[Net Debt]  mean  1year	|
|	60	|	15year	|	sum	|	[Net Debt]  sum  15year	|
|	60	|	5year	|	sum	|	[Net Debt]  sum  5year	|
|	60	|	7year	|	sum	|	[Net Debt]  sum  7year	|
|	60	|	10year	|	sum	|	[Net Debt]  sum  10year	|
|	60	|	3year	|	sum	|	[Net Debt]  sum  3year	|
|	60	|	1year	|	sum	|	[Net Debt]  sum  1year	|
|	60	|	15year	|	cagr	|	[Net Debt]  cagr  15year	|
|	60	|	5year	|	cagr	|	[Net Debt]  cagr  5year	|
|	60	|	7year	|	cagr	|	[Net Debt]  cagr  7year	|
|	60	|	10year	|	cagr	|	[Net Debt]  cagr  10year	|
|	60	|	3year	|	cagr	|	[Net Debt]  cagr  3year	|
|	60	|	1year	|	cagr	|	[Net Debt]  cagr  1year	|
|	60	|	last	|	psh	|	[Net Debt]  psh	|
|	61	|	15year	|	high	|	[Number of Shares]  high  15year	|
|	61	|	5year	|	high	|	[Number of Shares]  high  5year	|
|	61	|	7year	|	high	|	[Number of Shares]  high  7year	|
|	61	|	10year	|	high	|	[Number of Shares]  high  10year	|
|	61	|	3year	|	high	|	[Number of Shares]  high  3year	|
|	61	|	1year	|	high	|	[Number of Shares]  high  1year	|
|	61	|	last	|	latest	|	[Number of Shares]  latest	|
|	61	|	15year	|	low	|	[Number of Shares]  low  15year	|
|	61	|	5year	|	low	|	[Number of Shares]  low  5year	|
|	61	|	7year	|	low	|	[Number of Shares]  low  7year	|
|	61	|	10year	|	low	|	[Number of Shares]  low  10year	|
|	61	|	3year	|	low	|	[Number of Shares]  low  3year	|
|	61	|	1year	|	low	|	[Number of Shares]  low  1year	|
|	61	|	15year	|	mean	|	[Number of Shares]  mean  15year	|
|	61	|	5year	|	mean	|	[Number of Shares]  mean  5year	|
|	61	|	7year	|	mean	|	[Number of Shares]  mean  7year	|
|	61	|	10year	|	mean	|	[Number of Shares]  mean  10year	|
|	61	|	3year	|	mean	|	[Number of Shares]  mean  3year	|
|	61	|	1year	|	mean	|	[Number of Shares]  mean  1year	|
|	61	|	15year	|	cagr	|	[Number of Shares]  cagr  15year	|
|	61	|	5year	|	cagr	|	[Number of Shares]  cagr  5year	|
|	61	|	7year	|	cagr	|	[Number of Shares]  cagr  7year	|
|	61	|	10year	|	cagr	|	[Number of Shares]  cagr  10year	|
|	61	|	3year	|	cagr	|	[Number of Shares]  cagr  3year	|
|	61	|	1year	|	cagr	|	[Number of Shares]  cagr  1year	|
|	62	|	15year	|	high	|	[Operating Cash Flow]  high  15year	|
|	62	|	5year	|	high	|	[Operating Cash Flow]  high  5year	|
|	62	|	7year	|	high	|	[Operating Cash Flow]  high  7year	|
|	62	|	10year	|	high	|	[Operating Cash Flow]  high  10year	|
|	62	|	3year	|	high	|	[Operating Cash Flow]  high  3year	|
|	62	|	1year	|	high	|	[Operating Cash Flow]  high  1year	|
|	62	|	15year	|	low	|	[Operating Cash Flow]  low  15year	|
|	62	|	5year	|	low	|	[Operating Cash Flow]  low  5year	|
|	62	|	7year	|	low	|	[Operating Cash Flow]  low  7year	|
|	62	|	10year	|	low	|	[Operating Cash Flow]  low  10year	|
|	62	|	3year	|	low	|	[Operating Cash Flow]  low  3year	|
|	62	|	1year	|	low	|	[Operating Cash Flow]  low  1year	|
|	62	|	last	|	latest	|	[Operating Cash Flow]  latest	|
|	62	|	15year	|	mean	|	[Operating Cash Flow]  mean  15year	|
|	62	|	5year	|	mean	|	[Operating Cash Flow]  mean  5year	|
|	62	|	7year	|	mean	|	[Operating Cash Flow]  mean  7year	|
|	62	|	10year	|	mean	|	[Operating Cash Flow]  mean  10year	|
|	62	|	3year	|	mean	|	[Operating Cash Flow]  mean  3year	|
|	62	|	1year	|	mean	|	[Operating Cash Flow]  mean  1year	|
|	62	|	15year	|	sum	|	[Operating Cash Flow]  sum  15year	|
|	62	|	5year	|	sum	|	[Operating Cash Flow]  sum  5year	|
|	62	|	7year	|	sum	|	[Operating Cash Flow]  sum  7year	|
|	62	|	10year	|	sum	|	[Operating Cash Flow]  sum  10year	|
|	62	|	3year	|	sum	|	[Operating Cash Flow]  sum  3year	|
|	62	|	1year	|	sum	|	[Operating Cash Flow]  sum  1year	|
|	62	|	15year	|	cagr	|	[Operating Cash Flow]  cagr  15year	|
|	62	|	5year	|	cagr	|	[Operating Cash Flow]  cagr  5year	|
|	62	|	7year	|	cagr	|	[Operating Cash Flow]  cagr  7year	|
|	62	|	10year	|	cagr	|	[Operating Cash Flow]  cagr  10year	|
|	62	|	3year	|	cagr	|	[Operating Cash Flow]  cagr  3year	|
|	62	|	1year	|	cagr	|	[Operating Cash Flow]  cagr  1year	|
|	62	|	last	|	psh	|	[Operating Cash Flow]  psh	|
|	63	|	15year	|	high	|	[Free Cash Flow]  high  15year	|
|	63	|	5year	|	high	|	[Free Cash Flow]  high  5year	|
|	63	|	7year	|	high	|	[Free Cash Flow]  high  7year	|
|	63	|	10year	|	high	|	[Free Cash Flow]  high  10year	|
|	63	|	3year	|	high	|	[Free Cash Flow]  high  3year	|
|	63	|	1year	|	high	|	[Free Cash Flow]  high  1year	|
|	63	|	15year	|	low	|	[Free Cash Flow]  low  15year	|
|	63	|	5year	|	low	|	[Free Cash Flow]  low  5year	|
|	63	|	7year	|	low	|	[Free Cash Flow]  low  7year	|
|	63	|	10year	|	low	|	[Free Cash Flow]  low  10year	|
|	63	|	3year	|	low	|	[Free Cash Flow]  low  3year	|
|	63	|	1year	|	low	|	[Free Cash Flow]  low  1year	|
|	63	|	last	|	latest	|	[Free Cash Flow]  latest	|
|	63	|	15year	|	mean	|	[Free Cash Flow]  mean  15year	|
|	63	|	5year	|	mean	|	[Free Cash Flow]  mean  5year	|
|	63	|	7year	|	mean	|	[Free Cash Flow]  mean  7year	|
|	63	|	10year	|	mean	|	[Free Cash Flow]  mean  10year	|
|	63	|	3year	|	mean	|	[Free Cash Flow]  mean  3year	|
|	63	|	1year	|	mean	|	[Free Cash Flow]  mean  1year	|
|	63	|	15year	|	sum	|	[Free Cash Flow]  sum  15year	|
|	63	|	5year	|	sum	|	[Free Cash Flow]  sum  5year	|
|	63	|	7year	|	sum	|	[Free Cash Flow]  sum  7year	|
|	63	|	10year	|	sum	|	[Free Cash Flow]  sum  10year	|
|	63	|	3year	|	sum	|	[Free Cash Flow]  sum  3year	|
|	63	|	1year	|	sum	|	[Free Cash Flow]  sum  1year	|
|	63	|	15year	|	cagr	|	[Free Cash Flow]  cagr  15year	|
|	63	|	5year	|	cagr	|	[Free Cash Flow]  cagr  5year	|
|	63	|	7year	|	cagr	|	[Free Cash Flow]  cagr  7year	|
|	63	|	10year	|	cagr	|	[Free Cash Flow]  cagr  10year	|
|	63	|	3year	|	cagr	|	[Free Cash Flow]  cagr  3year	|
|	63	|	1year	|	cagr	|	[Free Cash Flow]  cagr  1year	|
|	63	|	last	|	psh	|	[Free Cash Flow]  psh	|
|	64	|	15year	|	high	|	[Capex]  high  15year	|
|	64	|	5year	|	high	|	[Capex]  high  5year	|
|	64	|	7year	|	high	|	[Capex]  high  7year	|
|	64	|	10year	|	high	|	[Capex]  high  10year	|
|	64	|	3year	|	high	|	[Capex]  high  3year	|
|	64	|	1year	|	high	|	[Capex]  high  1year	|
|	64	|	15year	|	low	|	[Capex]  low  15year	|
|	64	|	5year	|	low	|	[Capex]  low  5year	|
|	64	|	7year	|	low	|	[Capex]  low  7year	|
|	64	|	10year	|	low	|	[Capex]  low  10year	|
|	64	|	3year	|	low	|	[Capex]  low  3year	|
|	64	|	1year	|	low	|	[Capex]  low  1year	|
|	64	|	last	|	latest	|	[Capex]  latest	|
|	64	|	15year	|	mean	|	[Capex]  mean  15year	|
|	64	|	5year	|	mean	|	[Capex]  mean  5year	|
|	64	|	7year	|	mean	|	[Capex]  mean  7year	|
|	64	|	10year	|	mean	|	[Capex]  mean  10year	|
|	64	|	3year	|	mean	|	[Capex]  mean  3year	|
|	64	|	1year	|	mean	|	[Capex]  mean  1year	|
|	64	|	15year	|	sum	|	[Capex]  sum  15year	|
|	64	|	5year	|	sum	|	[Capex]  sum  5year	|
|	64	|	7year	|	sum	|	[Capex]  sum  7year	|
|	64	|	10year	|	sum	|	[Capex]  sum  10year	|
|	64	|	3year	|	sum	|	[Capex]  sum  3year	|
|	64	|	1year	|	sum	|	[Capex]  sum  1year	|
|	64	|	15year	|	cagr	|	[Capex]  cagr  15year	|
|	64	|	5year	|	cagr	|	[Capex]  cagr  5year	|
|	64	|	7year	|	cagr	|	[Capex]  cagr  7year	|
|	64	|	10year	|	cagr	|	[Capex]  cagr  10year	|
|	64	|	3year	|	cagr	|	[Capex]  cagr  3year	|
|	64	|	1year	|	cagr	|	[Capex]  cagr  1year	|
|	64	|	last	|	psh	|	[Capex]  psh	|
|	65	|	15year	|	high	|	[Cash flow for the year]  high  15year	|
|	65	|	5year	|	high	|	[Cash flow for the year]  high  5year	|
|	65	|	7year	|	high	|	[Cash flow for the year]  high  7year	|
|	65	|	10year	|	high	|	[Cash flow for the year]  high  10year	|
|	65	|	3year	|	high	|	[Cash flow for the year]  high  3year	|
|	65	|	1year	|	high	|	[Cash flow for the year]  high  1year	|
|	65	|	15year	|	low	|	[Cash flow for the year]  low  15year	|
|	65	|	5year	|	low	|	[Cash flow for the year]  low  5year	|
|	65	|	7year	|	low	|	[Cash flow for the year]  low  7year	|
|	65	|	10year	|	low	|	[Cash flow for the year]  low  10year	|
|	65	|	3year	|	low	|	[Cash flow for the year]  low  3year	|
|	65	|	1year	|	low	|	[Cash flow for the year]  low  1year	|
|	65	|	last	|	latest	|	[Cash flow for the year]  latest	|
|	65	|	15year	|	mean	|	[Cash flow for the year]  mean  15year	|
|	65	|	5year	|	mean	|	[Cash flow for the year]  mean  5year	|
|	65	|	7year	|	mean	|	[Cash flow for the year]  mean  7year	|
|	65	|	10year	|	mean	|	[Cash flow for the year]  mean  10year	|
|	65	|	3year	|	mean	|	[Cash flow for the year]  mean  3year	|
|	65	|	1year	|	mean	|	[Cash flow for the year]  mean  1year	|
|	65	|	15year	|	sum	|	[Cash flow for the year]  sum  15year	|
|	65	|	5year	|	sum	|	[Cash flow for the year]  sum  5year	|
|	65	|	7year	|	sum	|	[Cash flow for the year]  sum  7year	|
|	65	|	10year	|	sum	|	[Cash flow for the year]  sum  10year	|
|	65	|	3year	|	sum	|	[Cash flow for the year]  sum  3year	|
|	65	|	1year	|	sum	|	[Cash flow for the year]  sum  1year	|
|	65	|	15year	|	cagr	|	[Cash flow for the year]  cagr  15year	|
|	65	|	5year	|	cagr	|	[Cash flow for the year]  cagr  5year	|
|	65	|	7year	|	cagr	|	[Cash flow for the year]  cagr  7year	|
|	65	|	10year	|	cagr	|	[Cash flow for the year]  cagr  10year	|
|	65	|	3year	|	cagr	|	[Cash flow for the year]  cagr  3year	|
|	65	|	1year	|	cagr	|	[Cash flow for the year]  cagr  1year	|
|	65	|	last	|	psh	|	[Cash flow for the year]  psh	|
|	66	|	15year	|	high	|	[Ordinary Dividend]  high  15year	|
|	66	|	5year	|	high	|	[Ordinary Dividend]  high  5year	|
|	66	|	7year	|	high	|	[Ordinary Dividend]  high  7year	|
|	66	|	10year	|	high	|	[Ordinary Dividend]  high  10year	|
|	66	|	3year	|	high	|	[Ordinary Dividend]  high  3year	|
|	66	|	1year	|	high	|	[Ordinary Dividend]  high  1year	|
|	66	|	last	|	latest	|	[Ordinary Dividend]  latest	|
|	66	|	15year	|	low	|	[Ordinary Dividend]  low  15year	|
|	66	|	5year	|	low	|	[Ordinary Dividend]  low  5year	|
|	66	|	7year	|	low	|	[Ordinary Dividend]  low  7year	|
|	66	|	10year	|	low	|	[Ordinary Dividend]  low  10year	|
|	66	|	3year	|	low	|	[Ordinary Dividend]  low  3year	|
|	66	|	1year	|	low	|	[Ordinary Dividend]  low  1year	|
|	66	|	15year	|	mean	|	[Ordinary Dividend]  mean  15year	|
|	66	|	5year	|	mean	|	[Ordinary Dividend]  mean  5year	|
|	66	|	7year	|	mean	|	[Ordinary Dividend]  mean  7year	|
|	66	|	10year	|	mean	|	[Ordinary Dividend]  mean  10year	|
|	66	|	3year	|	mean	|	[Ordinary Dividend]  mean  3year	|
|	66	|	1year	|	mean	|	[Ordinary Dividend]  mean  1year	|
|	66	|	15year	|	sum	|	[Ordinary Dividend]  sum  15year	|
|	66	|	5year	|	sum	|	[Ordinary Dividend]  sum  5year	|
|	66	|	7year	|	sum	|	[Ordinary Dividend]  sum  7year	|
|	66	|	10year	|	sum	|	[Ordinary Dividend]  sum  10year	|
|	66	|	3year	|	sum	|	[Ordinary Dividend]  sum  3year	|
|	66	|	1year	|	sum	|	[Ordinary Dividend]  sum  1year	|
|	66	|	15year	|	cagr	|	[Ordinary Dividend]  cagr  15year	|
|	66	|	5year	|	cagr	|	[Ordinary Dividend]  cagr  5year	|
|	66	|	7year	|	cagr	|	[Ordinary Dividend]  cagr  7year	|
|	66	|	10year	|	cagr	|	[Ordinary Dividend]  cagr  10year	|
|	66	|	3year	|	cagr	|	[Ordinary Dividend]  cagr  3year	|
|	66	|	1year	|	cagr	|	[Ordinary Dividend]  cagr  1year	|
|	7	|	15year	|	high	|	[Dividend]  high  15year	|
|	7	|	5year	|	high	|	[Dividend]  high  5year	|
|	7	|	7year	|	high	|	[Dividend]  high  7year	|
|	7	|	10year	|	high	|	[Dividend]  high  10year	|
|	7	|	3year	|	high	|	[Dividend]  high  3year	|
|	7	|	1year	|	high	|	[Dividend]  high  1year	|
|	7	|	last	|	latest	|	[Dividend]  latest	|
|	7	|	15year	|	low	|	[Dividend]  low  15year	|
|	7	|	5year	|	low	|	[Dividend]  low  5year	|
|	7	|	7year	|	low	|	[Dividend]  low  7year	|
|	7	|	10year	|	low	|	[Dividend]  low  10year	|
|	7	|	3year	|	low	|	[Dividend]  low  3year	|
|	7	|	1year	|	low	|	[Dividend]  low  1year	|
|	7	|	15year	|	mean	|	[Dividend]  mean  15year	|
|	7	|	5year	|	mean	|	[Dividend]  mean  5year	|
|	7	|	7year	|	mean	|	[Dividend]  mean  7year	|
|	7	|	10year	|	mean	|	[Dividend]  mean  10year	|
|	7	|	3year	|	mean	|	[Dividend]  mean  3year	|
|	7	|	1year	|	mean	|	[Dividend]  mean  1year	|
|	7	|	15year	|	sum	|	[Dividend]  sum  15year	|
|	7	|	5year	|	sum	|	[Dividend]  sum  5year	|
|	7	|	7year	|	sum	|	[Dividend]  sum  7year	|
|	7	|	10year	|	sum	|	[Dividend]  sum  10year	|
|	7	|	3year	|	sum	|	[Dividend]  sum  3year	|
|	7	|	1year	|	sum	|	[Dividend]  sum  1year	|
|	7	|	15year	|	cagr	|	[Dividend]  cagr  15year	|
|	7	|	5year	|	cagr	|	[Dividend]  cagr  5year	|
|	7	|	7year	|	cagr	|	[Dividend]  cagr  7year	|
|	7	|	10year	|	cagr	|	[Dividend]  cagr  10year	|
|	7	|	3year	|	cagr	|	[Dividend]  cagr  3year	|
|	7	|	1year	|	cagr	|	[Dividend]  cagr  1year	|
|	74	|	15year	|	high	|	[P/EBITDA]  high  15year	|
|	74	|	5year	|	high	|	[P/EBITDA]  high  5year	|
|	74	|	7year	|	high	|	[P/EBITDA]  high  7year	|
|	74	|	10year	|	high	|	[P/EBITDA]  high  10year	|
|	74	|	3year	|	high	|	[P/EBITDA]  high  3year	|
|	74	|	1year	|	high	|	[P/EBITDA]  high  1year	|
|	74	|	last	|	latest	|	[P/EBITDA]  latest	|
|	74	|	15year	|	low	|	[P/EBITDA]  low  15year	|
|	74	|	5year	|	low	|	[P/EBITDA]  low  5year	|
|	74	|	7year	|	low	|	[P/EBITDA]  low  7year	|
|	74	|	10year	|	low	|	[P/EBITDA]  low  10year	|
|	74	|	3year	|	low	|	[P/EBITDA]  low  3year	|
|	74	|	1year	|	low	|	[P/EBITDA]  low  1year	|
|	74	|	15year	|	mean	|	[P/EBITDA]  mean  15year	|
|	74	|	5year	|	mean	|	[P/EBITDA]  mean  5year	|
|	74	|	7year	|	mean	|	[P/EBITDA]  mean  7year	|
|	74	|	10year	|	mean	|	[P/EBITDA]  mean  10year	|
|	74	|	3year	|	mean	|	[P/EBITDA]  mean  3year	|
|	74	|	1year	|	mean	|	[P/EBITDA]  mean  1year	|
|	74	|	15year	|	cagr	|	[P/EBITDA]  cagr  15year	|
|	74	|	5year	|	cagr	|	[P/EBITDA]  cagr  5year	|
|	74	|	7year	|	cagr	|	[P/EBITDA]  cagr  7year	|
|	74	|	10year	|	cagr	|	[P/EBITDA]  cagr  10year	|
|	74	|	3year	|	cagr	|	[P/EBITDA]  cagr  3year	|
|	74	|	1year	|	cagr	|	[P/EBITDA]  cagr  1year	|
|	75	|	15year	|	high	|	[P/EBIT]  high  15year	|
|	75	|	5year	|	high	|	[P/EBIT]  high  5year	|
|	75	|	7year	|	high	|	[P/EBIT]  high  7year	|
|	75	|	10year	|	high	|	[P/EBIT]  high  10year	|
|	75	|	3year	|	high	|	[P/EBIT]  high  3year	|
|	75	|	1year	|	high	|	[P/EBIT]  high  1year	|
|	75	|	last	|	latest	|	[P/EBIT]  latest	|
|	75	|	15year	|	low	|	[P/EBIT]  low  15year	|
|	75	|	5year	|	low	|	[P/EBIT]  low  5year	|
|	75	|	7year	|	low	|	[P/EBIT]  low  7year	|
|	75	|	10year	|	low	|	[P/EBIT]  low  10year	|
|	75	|	3year	|	low	|	[P/EBIT]  low  3year	|
|	75	|	1year	|	low	|	[P/EBIT]  low  1year	|
|	75	|	15year	|	mean	|	[P/EBIT]  mean  15year	|
|	75	|	5year	|	mean	|	[P/EBIT]  mean  5year	|
|	75	|	7year	|	mean	|	[P/EBIT]  mean  7year	|
|	75	|	10year	|	mean	|	[P/EBIT]  mean  10year	|
|	75	|	3year	|	mean	|	[P/EBIT]  mean  3year	|
|	75	|	1year	|	mean	|	[P/EBIT]  mean  1year	|
|	75	|	15year	|	cagr	|	[P/EBIT]  cagr  15year	|
|	75	|	5year	|	cagr	|	[P/EBIT]  cagr  5year	|
|	75	|	7year	|	cagr	|	[P/EBIT]  cagr  7year	|
|	75	|	10year	|	cagr	|	[P/EBIT]  cagr  10year	|
|	75	|	3year	|	cagr	|	[P/EBIT]  cagr  3year	|
|	75	|	1year	|	cagr	|	[P/EBIT]  cagr  1year	|
|	76	|	15year	|	high	|	[P/FCF]  high  15year	|
|	76	|	5year	|	high	|	[P/FCF]  high  5year	|
|	76	|	7year	|	high	|	[P/FCF]  high  7year	|
|	76	|	10year	|	high	|	[P/FCF]  high  10year	|
|	76	|	3year	|	high	|	[P/FCF]  high  3year	|
|	76	|	1year	|	high	|	[P/FCF]  high  1year	|
|	76	|	last	|	latest	|	[P/FCF]  latest	|
|	76	|	15year	|	low	|	[P/FCF]  low  15year	|
|	76	|	5year	|	low	|	[P/FCF]  low  5year	|
|	76	|	7year	|	low	|	[P/FCF]  low  7year	|
|	76	|	10year	|	low	|	[P/FCF]  low  10year	|
|	76	|	3year	|	low	|	[P/FCF]  low  3year	|
|	76	|	1year	|	low	|	[P/FCF]  low  1year	|
|	76	|	15year	|	mean	|	[P/FCF]  mean  15year	|
|	76	|	5year	|	mean	|	[P/FCF]  mean  5year	|
|	76	|	7year	|	mean	|	[P/FCF]  mean  7year	|
|	76	|	10year	|	mean	|	[P/FCF]  mean  10year	|
|	76	|	3year	|	mean	|	[P/FCF]  mean  3year	|
|	76	|	1year	|	mean	|	[P/FCF]  mean  1year	|
|	76	|	15year	|	cagr	|	[P/FCF]  cagr  15year	|
|	76	|	5year	|	cagr	|	[P/FCF]  cagr  5year	|
|	76	|	7year	|	cagr	|	[P/FCF]  cagr  7year	|
|	76	|	10year	|	cagr	|	[P/FCF]  cagr  10year	|
|	76	|	3year	|	cagr	|	[P/FCF]  cagr  3year	|
|	76	|	1year	|	cagr	|	[P/FCF]  cagr  1year	|
|	78	|	15year	|	high	|	[EV/OCF]  high  15year	|
|	78	|	5year	|	high	|	[EV/OCF]  high  5year	|
|	78	|	7year	|	high	|	[EV/OCF]  high  7year	|
|	78	|	10year	|	high	|	[EV/OCF]  high  10year	|
|	78	|	3year	|	high	|	[EV/OCF]  high  3year	|
|	78	|	1year	|	high	|	[EV/OCF]  high  1year	|
|	78	|	last	|	latest	|	[EV/OCF]  latest	|
|	78	|	15year	|	low	|	[EV/OCF]  low  15year	|
|	78	|	5year	|	low	|	[EV/OCF]  low  5year	|
|	78	|	7year	|	low	|	[EV/OCF]  low  7year	|
|	78	|	10year	|	low	|	[EV/OCF]  low  10year	|
|	78	|	3year	|	low	|	[EV/OCF]  low  3year	|
|	78	|	1year	|	low	|	[EV/OCF]  low  1year	|
|	78	|	15year	|	mean	|	[EV/OCF]  mean  15year	|
|	78	|	5year	|	mean	|	[EV/OCF]  mean  5year	|
|	78	|	7year	|	mean	|	[EV/OCF]  mean  7year	|
|	78	|	10year	|	mean	|	[EV/OCF]  mean  10year	|
|	78	|	3year	|	mean	|	[EV/OCF]  mean  3year	|
|	78	|	1year	|	mean	|	[EV/OCF]  mean  1year	|
|	78	|	15year	|	cagr	|	[EV/OCF]  cagr  15year	|
|	78	|	5year	|	cagr	|	[EV/OCF]  cagr  5year	|
|	78	|	7year	|	cagr	|	[EV/OCF]  cagr  7year	|
|	78	|	10year	|	cagr	|	[EV/OCF]  cagr  10year	|
|	78	|	3year	|	cagr	|	[EV/OCF]  cagr  3year	|
|	78	|	1year	|	cagr	|	[EV/OCF]  cagr  1year	|
|	8	|	15year	|	high	|	[Book value/share]  high  15year	|
|	8	|	5year	|	high	|	[Book value/share]  high  5year	|
|	8	|	7year	|	high	|	[Book value/share]  high  7year	|
|	8	|	10year	|	high	|	[Book value/share]  high  10year	|
|	8	|	3year	|	high	|	[Book value/share]  high  3year	|
|	8	|	1year	|	high	|	[Book value/share]  high  1year	|
|	8	|	last	|	latest	|	[Book value/share]  latest	|
|	8	|	15year	|	low	|	[Book value/share]  low  15year	|
|	8	|	5year	|	low	|	[Book value/share]  low  5year	|
|	8	|	7year	|	low	|	[Book value/share]  low  7year	|
|	8	|	10year	|	low	|	[Book value/share]  low  10year	|
|	8	|	3year	|	low	|	[Book value/share]  low  3year	|
|	8	|	1year	|	low	|	[Book value/share]  low  1year	|
|	8	|	15year	|	mean	|	[Book value/share]  mean  15year	|
|	8	|	5year	|	mean	|	[Book value/share]  mean  5year	|
|	8	|	7year	|	mean	|	[Book value/share]  mean  7year	|
|	8	|	10year	|	mean	|	[Book value/share]  mean  10year	|
|	8	|	3year	|	mean	|	[Book value/share]  mean  3year	|
|	8	|	1year	|	mean	|	[Book value/share]  mean  1year	|
|	8	|	15year	|	sum	|	[Book value/share]  sum  15year	|
|	8	|	5year	|	sum	|	[Book value/share]  sum  5year	|
|	8	|	7year	|	sum	|	[Book value/share]  sum  7year	|
|	8	|	10year	|	sum	|	[Book value/share]  sum  10year	|
|	8	|	3year	|	sum	|	[Book value/share]  sum  3year	|
|	8	|	1year	|	sum	|	[Book value/share]  sum  1year	|
|	8	|	15year	|	cagr	|	[Book value/share]  cagr  15year	|
|	8	|	5year	|	cagr	|	[Book value/share]  cagr  5year	|
|	8	|	7year	|	cagr	|	[Book value/share]  cagr  7year	|
|	8	|	10year	|	cagr	|	[Book value/share]  cagr  10year	|
|	8	|	3year	|	cagr	|	[Book value/share]  cagr  3year	|
|	8	|	1year	|	cagr	|	[Book value/share]  cagr  1year	|
|	9	|	15year	|	high	|	[P/(E)x]  high  15year	|
|	9	|	5year	|	high	|	[P/(E)x]  high  5year	|
|	9	|	7year	|	high	|	[P/(E)x]  high  7year	|
|	9	|	10year	|	high	|	[P/(E)x]  high  10year	|
|	9	|	3year	|	high	|	[P/(E)x]  high  3year	|
|	9	|	last	|	latest	|	[P/(E)x]  latest	|
|	9	|	15year	|	low	|	[P/(E)x]  low  15year	|
|	9	|	5year	|	low	|	[P/(E)x]  low  5year	|
|	9	|	7year	|	low	|	[P/(E)x]  low  7year	|
|	9	|	10year	|	low	|	[P/(E)x]  low  10year	|
|	9	|	3year	|	low	|	[P/(E)x]  low  3year	|
|	9	|	15year	|	mean	|	[P/(E)x]  mean  15year	|
|	9	|	5year	|	mean	|	[P/(E)x]  mean  5year	|
|	9	|	7year	|	mean	|	[P/(E)x]  mean  7year	|
|	9	|	10year	|	mean	|	[P/(E)x]  mean  10year	|
|	9	|	3year	|	mean	|	[P/(E)x]  mean  3year	|
|	92	|	15year	|	high	|	[Intang.assets-%]  high  15year	|
|	92	|	5year	|	high	|	[Intang.assets-%]  high  5year	|
|	92	|	7year	|	high	|	[Intang.assets-%]  high  7year	|
|	92	|	10year	|	high	|	[Intang.assets-%]  high  10year	|
|	92	|	3year	|	high	|	[Intang.assets-%]  high  3year	|
|	92	|	1year	|	high	|	[Intang.assets-%]  high  1year	|
|	92	|	last	|	latest	|	[Intang.assets-%]  latest 	|
|	92	|	15year	|	low	|	[Intang.assets-%]  low  15year	|
|	92	|	5year	|	low	|	[Intang.assets-%]  low  5year	|
|	92	|	7year	|	low	|	[Intang.assets-%]  low  7year	|
|	92	|	10year	|	low	|	[Intang.assets-%]  low  10year	|
|	92	|	3year	|	low	|	[Intang.assets-%]  low  3year	|
|	92	|	1year	|	low	|	[Intang.assets-%]  low  1year	|
|	92	|	15year	|	mean	|	[Intang.assets-%]  mean  15year	|
|	92	|	5year	|	mean	|	[Intang.assets-%]  mean  5year	|
|	92	|	7year	|	mean	|	[Intang.assets-%]  mean  7year	|
|	92	|	10year	|	mean	|	[Intang.assets-%]  mean  10year	|
|	92	|	3year	|	mean	|	[Intang.assets-%]  mean  3year	|
|	92	|	1year	|	mean	|	[Intang.assets-%]  mean  1year	|
|	92	|	15year	|	cagr	|	[Intang.assets-%]  cagr  15year	|
|	92	|	5year	|	cagr	|	[Intang.assets-%]  cagr  5year	|
|	92	|	7year	|	cagr	|	[Intang.assets-%]  cagr  7year	|
|	92	|	10year	|	cagr	|	[Intang.assets-%]  cagr  10year	|
|	92	|	3year	|	cagr	|	[Intang.assets-%]  cagr  3year	|
|	92	|	1year	|	cagr	|	[Intang.assets-%]  cagr  1year	|
|	93	|	15year	|	high	|	[Workingcapital-%]  high  15year	|
|	93	|	5year	|	high	|	[Workingcapital-%]  high  5year	|
|	93	|	7year	|	high	|	[Workingcapital-%]  high  7year	|
|	93	|	10year	|	high	|	[Workingcapital-%]  high  10year	|
|	93	|	3year	|	high	|	[Workingcapital-%]  high  3year	|
|	93	|	1year	|	high	|	[Workingcapital-%]  high  1year	|
|	93	|	last	|	latest	|	[Workingcapital-%]  latest	|
|	93	|	15year	|	low	|	[Workingcapital-%]  low  15year	|
|	93	|	5year	|	low	|	[Workingcapital-%]  low  5year	|
|	93	|	7year	|	low	|	[Workingcapital-%]  low  7year	|
|	93	|	10year	|	low	|	[Workingcapital-%]  low  10year	|
|	93	|	3year	|	low	|	[Workingcapital-%]  low  3year	|
|	93	|	1year	|	low	|	[Workingcapital-%]  low  1year	|
|	93	|	15year	|	mean	|	[Workingcapital-%]  mean  15year	|
|	93	|	5year	|	mean	|	[Workingcapital-%]  mean  5year	|
|	93	|	7year	|	mean	|	[Workingcapital-%]  mean  7year	|
|	93	|	10year	|	mean	|	[Workingcapital-%]  mean  10year	|
|	93	|	3year	|	mean	|	[Workingcapital-%]  mean  3year	|
|	93	|	1year	|	mean	|	[Workingcapital-%]  mean  1year	|
|	93	|	15year	|	cagr	|	[Workingcapital-%]  cagr  15year	|
|	93	|	5year	|	cagr	|	[Workingcapital-%]  cagr  5year	|
|	93	|	7year	|	cagr	|	[Workingcapital-%]  cagr  7year	|
|	93	|	10year	|	cagr	|	[Workingcapital-%]  cagr  10year	|
|	93	|	3year	|	cagr	|	[Workingcapital-%]  cagr  3year	|
|	93	|	1year	|	cagr	|	[Workingcapital-%]  cagr  1year	|
|	94	|	15year	|	high	|	[Revenue growth]  high  15year	|
|	94	|	5year	|	high	|	[Revenue growth]  high  5year	|
|	94	|	7year	|	high	|	[Revenue growth]  high  7year	|
|	94	|	10year	|	high	|	[Revenue growth]  high  10year	|
|	94	|	3year	|	high	|	[Revenue growth]  high  3year	|
|	94	|	1year	|	high	|	[Revenue growth]  high  1year	|
|	94	|	15year	|	low	|	[Revenue growth]  low  15year	|
|	94	|	5year	|	low	|	[Revenue growth]  low  5year	|
|	94	|	7year	|	low	|	[Revenue growth]  low  7year	|
|	94	|	10year	|	low	|	[Revenue growth]  low  10year	|
|	94	|	3year	|	low	|	[Revenue growth]  low  3year	|
|	94	|	1year	|	low	|	[Revenue growth]  low  1year	|
|	94	|	last	|	quarter	|	[Revenue growth]  quarter	|
|	94	|	15year	|	mean	|	[Revenue growth]  mean  15year	|
|	94	|	5year	|	mean	|	[Revenue growth]  mean  5year	|
|	94	|	7year	|	mean	|	[Revenue growth]  mean  7year	|
|	94	|	10year	|	mean	|	[Revenue growth]  mean  10year	|
|	94	|	3year	|	mean	|	[Revenue growth]  mean  3year	|
|	94	|	1year	|	mean	|	[Revenue growth]  mean  1year	|
|	94	|	15year	|	cagr	|	[Revenue growth]  cagr  15year	|
|	94	|	5year	|	cagr	|	[Revenue growth]  cagr  5year	|
|	94	|	7year	|	cagr	|	[Revenue growth]  cagr  7year	|
|	94	|	10year	|	cagr	|	[Revenue growth]  cagr  10year	|
|	94	|	3year	|	cagr	|	[Revenue growth]  cagr  3year	|
|	94	|	1year	|	cagr	|	[Revenue growth]  cagr  1year	|
|	97	|	15year	|	high	|	[Earnings growth]  high  15year	|
|	97	|	5year	|	high	|	[Earnings growth]  high  5year	|
|	97	|	7year	|	high	|	[Earnings growth]  high  7year	|
|	97	|	10year	|	high	|	[Earnings growth]  high  10year	|
|	97	|	3year	|	high	|	[Earnings growth]  high  3year	|
|	97	|	1year	|	high	|	[Earnings growth]  high  1year	|
|	97	|	15year	|	low	|	[Earnings growth]  low  15year	|
|	97	|	5year	|	low	|	[Earnings growth]  low  5year	|
|	97	|	7year	|	low	|	[Earnings growth]  low  7year	|
|	97	|	10year	|	low	|	[Earnings growth]  low  10year	|
|	97	|	3year	|	low	|	[Earnings growth]  low  3year	|
|	97	|	1year	|	low	|	[Earnings growth]  low  1year	|
|	97	|	last	|	quarter	|	[Earnings growth]  quarter	|
|	97	|	15year	|	mean	|	[Earnings growth]  mean  15year	|
|	97	|	5year	|	mean	|	[Earnings growth]  mean  5year	|
|	97	|	7year	|	mean	|	[Earnings growth]  mean  7year	|
|	97	|	10year	|	mean	|	[Earnings growth]  mean  10year	|
|	97	|	3year	|	mean	|	[Earnings growth]  mean  3year	|
|	97	|	1year	|	mean	|	[Earnings growth]  mean  1year	|
|	97	|	15year	|	cagr	|	[Earnings growth]  cagr  15year	|
|	97	|	5year	|	cagr	|	[Earnings growth]  cagr  5year	|
|	97	|	7year	|	cagr	|	[Earnings growth]  cagr  7year	|
|	97	|	10year	|	cagr	|	[Earnings growth]  cagr  10year	|
|	97	|	3year	|	cagr	|	[Earnings growth]  cagr  3year	|
|	97	|	1year	|	cagr	|	[Earnings growth]  cagr  1year	|
|	98	|	15year	|	high	|	[Dividend growth]  high  15year	|
|	98	|	5year	|	high	|	[Dividend growth]  high  5year	|
|	98	|	7year	|	high	|	[Dividend growth]  high  7year	|
|	98	|	10year	|	high	|	[Dividend growth]  high  10year	|
|	98	|	3year	|	high	|	[Dividend growth]  high  3year	|
|	98	|	1year	|	high	|	[Dividend growth]  high  1year	|
|	98	|	15year	|	low	|	[Dividend growth]  low  15year	|
|	98	|	5year	|	low	|	[Dividend growth]  low  5year	|
|	98	|	7year	|	low	|	[Dividend growth]  low  7year	|
|	98	|	10year	|	low	|	[Dividend growth]  low  10year	|
|	98	|	3year	|	low	|	[Dividend growth]  low  3year	|
|	98	|	1year	|	low	|	[Dividend growth]  low  1year	|
|	98	|	15year	|	cagr	|	[Dividend growth]  cagr  15year	|
|	98	|	5year	|	cagr	|	[Dividend growth]  cagr  5year	|
|	98	|	7year	|	cagr	|	[Dividend growth]  cagr  7year	|
|	98	|	10year	|	cagr	|	[Dividend growth]  cagr  10year	|
|	98	|	3year	|	cagr	|	[Dividend growth]  cagr  3year	|
|	98	|	1year	|	cagr	|	[Dividend growth]  cagr  1year	|
|	99	|	15year	|	high	|	[Book Value growth]  high  15year	|
|	99	|	5year	|	high	|	[Book Value growth]  high  5year	|
|	99	|	7year	|	high	|	[Book Value growth]  high  7year	|
|	99	|	10year	|	high	|	[Book Value growth]  high  10year	|
|	99	|	3year	|	high	|	[Book Value growth]  high  3year	|
|	99	|	1year	|	high	|	[Book Value growth]  high  1year	|
|	99	|	15year	|	low	|	[Book Value growth]  low  15year	|
|	99	|	5year	|	low	|	[Book Value growth]  low  5year	|
|	99	|	7year	|	low	|	[Book Value growth]  low  7year	|
|	99	|	10year	|	low	|	[Book Value growth]  low  10year	|
|	99	|	3year	|	low	|	[Book Value growth]  low  3year	|
|	99	|	1year	|	low	|	[Book Value growth]  low  1year	|
|	99	|	last	|	quarter	|	[Book Value growth]  quarter	|
|	99	|	15year	|	mean	|	[Book Value growth]  mean  15year	|
|	99	|	5year	|	mean	|	[Book Value growth]  mean  5year	|
|	99	|	7year	|	mean	|	[Book Value growth]  mean  7year	|
|	99	|	10year	|	mean	|	[Book Value growth]  mean  10year	|
|	99	|	3year	|	mean	|	[Book Value growth]  mean  3year	|
|	99	|	1year	|	mean	|	[Book Value growth]  mean  1year	|
|	99	|	15year	|	cagr	|	[Book Value growth]  cagr  15year	|
|	99	|	5year	|	cagr	|	[Book Value growth]  cagr  5year	|
|	99	|	7year	|	cagr	|	[Book Value growth]  cagr  7year	|
|	99	|	10year	|	cagr	|	[Book Value growth]  cagr  10year	|
|	99	|	3year	|	cagr	|	[Book Value growth]  cagr  3year	|
|	99	|	1year	|	cagr	|	[Book Value growth]  cagr  1year	|


|	41	|	7year	|	low	|	[Net Debt]  low  7year	|
|	41	|	10year	|	low	|	[Net Debt]  low  10year	|
|	41	|	3year	|	low	|	[Net Debt]  low  3year	|
|	41	|	1year	|	low	|	[Net Debt]  low  1year	|
|	41	|	15year	|	mean	|	[Net Debt]  mean  15year	|
|	41	|	5year	|	mean	|	[Net Debt]  mean  5year	|
|	41	|	7year	|	mean	|	[Net Debt]  mean  7year	|
|	41	|	10year	|	mean	|	[Net Debt]  mean  10year	|
|	41	|	3year	|	mean	|	[Net Debt]  mean  3year	|
|	41	|	1year	|	mean	|	[Net Debt]  mean  1year	|
|	41	|	15year	|	cagr	|	[Net Debt]  cagr  15year	|
|	41	|	5year	|	cagr	|	[Net Debt]  cagr  5year	|
|	41	|	7year	|	cagr	|	[Net Debt]  cagr  7year	|
|	41	|	10year	|	cagr	|	[Net Debt]  cagr  10year	|
|	41	|	3year	|	cagr	|	[Net Debt]  cagr  3year	|
|	41	|	1year	|	cagr	|	[Net Debt]  cagr  1year	|
|	42	|	15year	|	high	|	[Net Debt / EBITDA]  high  15year	|
|	42	|	5year	|	high	|	[Net Debt / EBITDA]  high  5year	|
|	42	|	7year	|	high	|	[Net Debt / EBITDA]  high  7year	|
|	42	|	10year	|	high	|	[Net Debt / EBITDA]  high  10year	|
|	42	|	3year	|	high	|	[Net Debt / EBITDA]  high  3year	|
|	42	|	1year	|	high	|	[Net Debt / EBITDA]  high  1year	|
|	42	|	last	|	latest	|	[Net Debt / EBITDA]  latest	|
|	42	|	15year	|	low	|	[Net Debt / EBITDA]  low  15year	|
|	42	|	5year	|	low	|	[Net Debt / EBITDA]  low  5year	|
|	42	|	7year	|	low	|	[Net Debt / EBITDA]  low  7year	|
|	42	|	10year	|	low	|	[Net Debt / EBITDA]  low  10year	|
|	42	|	3year	|	low	|	[Net Debt / EBITDA]  low  3year	|
|	42	|	1year	|	low	|	[Net Debt / EBITDA]  low  1year	|
|	42	|	15year	|	mean	|	[Net Debt / EBITDA]  mean  15year	|
|	42	|	5year	|	mean	|	[Net Debt / EBITDA]  mean  5year	|
|	42	|	7year	|	mean	|	[Net Debt / EBITDA]  mean  7year	|
|	42	|	10year	|	mean	|	[Net Debt / EBITDA]  mean  10year	|
|	42	|	3year	|	mean	|	[Net Debt / EBITDA]  mean  3year	|
|	42	|	1year	|	mean	|	[Net Debt / EBITDA]  mean  1year	|
|	42	|	15year	|	cagr	|	[Net Debt / EBITDA]  cagr  15year	|
|	42	|	5year	|	cagr	|	[Net Debt / EBITDA]  cagr  5year	|
|	42	|	7year	|	cagr	|	[Net Debt / EBITDA]  cagr  7year	|
|	42	|	10year	|	cagr	|	[Net Debt / EBITDA]  cagr  10year	|
|	42	|	3year	|	cagr	|	[Net Debt / EBITDA]  cagr  3year	|
|	42	|	1year	|	cagr	|	[Net Debt / EBITDA]  cagr  1year	|
|	44	|	15year	|	high	|	[Current ratio]  high  15year	|
|	44	|	5year	|	high	|	[Current ratio]  high  5year	|
|	44	|	7year	|	high	|	[Current ratio]  high  7year	|
|	44	|	10year	|	high	|	[Current ratio]  high  10year	|
|	44	|	3year	|	high	|	[Current ratio]  high  3year	|
|	44	|	1year	|	high	|	[Current ratio]  high  1year	|
|	44	|	last	|	latest	|	[Current ratio]  latest	|
|	44	|	15year	|	low	|	[Current ratio]  low  15year	|
|	44	|	5year	|	low	|	[Current ratio]  low  5year	|
|	44	|	7year	|	low	|	[Current ratio]  low  7year	|
|	44	|	10year	|	low	|	[Current ratio]  low  10year	|
|	44	|	3year	|	low	|	[Current ratio]  low  3year	|
|	44	|	1year	|	low	|	[Current ratio]  low  1year	|
|	44	|	15year	|	mean	|	[Current ratio]  mean  15year	|
|	44	|	5year	|	mean	|	[Current ratio]  mean  5year	|
|	44	|	7year	|	mean	|	[Current ratio]  mean  7year	|
|	44	|	10year	|	mean	|	[Current ratio]  mean  10year	|
|	44	|	3year	|	mean	|	[Current ratio]  mean  3year	|
|	44	|	1year	|	mean	|	[Current ratio]  mean  1year	|
|	44	|	15year	|	cagr	|	[Current ratio]  cagr  15year	|
|	44	|	5year	|	cagr	|	[Current ratio]  cagr  5year	|
|	44	|	7year	|	cagr	|	[Current ratio]  cagr  7year	|
|	44	|	10year	|	cagr	|	[Current ratio]  cagr  10year	|
|	44	|	3year	|	cagr	|	[Current ratio]  cagr  3year	|
|	44	|	1year	|	cagr	|	[Current ratio]  cagr  1year	|
|	45	|	15year	|	high	|	[W.Cap/N.C.liab.]  high  15year	|
|	45	|	5year	|	high	|	[W.Cap/N.C.liab.]  high  5year	|
|	45	|	7year	|	high	|	[W.Cap/N.C.liab.]  high  7year	|
|	45	|	10year	|	high	|	[W.Cap/N.C.liab.]  high  10year	|
|	45	|	3year	|	high	|	[W.Cap/N.C.liab.]  high  3year	|
|	45	|	1year	|	high	|	[W.Cap/N.C.liab.]  high  1year	|
|	45	|	last	|	latest	|	[W.Cap/N.C.liab.]  latest	|
|	45	|	15year	|	low	|	[W.Cap/N.C.liab.]  low  15year	|
|	45	|	5year	|	low	|	[W.Cap/N.C.liab.]  low  5year	|
|	45	|	7year	|	low	|	[W.Cap/N.C.liab.]  low  7year	|
|	45	|	10year	|	low	|	[W.Cap/N.C.liab.]  low  10year	|
|	45	|	3year	|	low	|	[W.Cap/N.C.liab.]  low  3year	|
|	45	|	1year	|	low	|	[W.Cap/N.C.liab.]  low  1year	|
|	45	|	15year	|	mean	|	[W.Cap/N.C.liab.]  mean  15year	|
|	45	|	5year	|	mean	|	[W.Cap/N.C.liab.]  mean  5year	|
|	45	|	7year	|	mean	|	[W.Cap/N.C.liab.]  mean  7year	|
|	45	|	10year	|	mean	|	[W.Cap/N.C.liab.]  mean  10year	|
|	45	|	3year	|	mean	|	[W.Cap/N.C.liab.]  mean  3year	|
|	45	|	1year	|	mean	|	[W.Cap/N.C.liab.]  mean  1year	|
|	45	|	15year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  15year	|
|	45	|	5year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  5year	|
|	45	|	7year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  7year	|
|	45	|	10year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  10year	|
|	45	|	3year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  3year	|
|	45	|	1year	|	cagr	|	[W.Cap/N.C.liab.]  cagr  1year	|
|	46	|	15year	|	high	|	[Cash-%]  high  15year	|
|	46	|	5year	|	high	|	[Cash-%]  high  5year	|
|	46	|	7year	|	high	|	[Cash-%]  high  7year	|
|	46	|	10year	|	high	|	[Cash-%]  high  10year	|
|	46	|	3year	|	high	|	[Cash-%]  high  3year	|
|	46	|	1year	|	high	|	[Cash-%]  high  1year	|
|	46	|	last	|	latest	|	[Cash-%]  latest	|
|	46	|	15year	|	low	|	[Cash-%]  low  15year	|
|	46	|	5year	|	low	|	[Cash-%]  low  5year	|
|	46	|	7year	|	low	|	[Cash-%]  low  7year	|
|	46	|	10year	|	low	|	[Cash-%]  low  10year	|
|	46	|	3year	|	low	|	[Cash-%]  low  3year	|
|	46	|	1year	|	low	|	[Cash-%]  low  1year	|
|	46	|	15year	|	mean	|	[Cash-%]  mean  15year	|
|	46	|	5year	|	mean	|	[Cash-%]  mean  5year	|
|	46	|	7year	|	mean	|	[Cash-%]  mean  7year	|
|	46	|	10year	|	mean	|	[Cash-%]  mean  10year	|
|	46	|	3year	|	mean	|	[Cash-%]  mean  3year	|
|	46	|	1year	|	mean	|	[Cash-%]  mean  1year	|
|	46	|	15year	|	cagr	|	[Cash-%]  cagr  15year	|
|	46	|	5year	|	cagr	|	[Cash-%]  cagr  5year	|
|	46	|	7year	|	cagr	|	[Cash-%]  cagr  7year	|
|	46	|	10year	|	cagr	|	[Cash-%]  cagr  10year	|
|	46	|	3year	|	cagr	|	[Cash-%]  cagr  3year	|
|	46	|	1year	|	cagr	|	[Cash-%]  cagr  1year	|
|	49	|	15year	|	high	|	[Enterprise Value]  high  15year	|
|	49	|	5year	|	high	|	[Enterprise Value]  high  5year	|
|	49	|	7year	|	high	|	[Enterprise Value]  high  7year	|
|	49	|	10year	|	high	|	[Enterprise Value]  high  10year	|
|	49	|	3year	|	high	|	[Enterprise Value]  high  3year	|
|	49	|	1year	|	high	|	[Enterprise Value]  high  1year	|
|	49	|	last	|	latest	|	[Enterprise Value]  latest	|
|	49	|	15year	|	low	|	[Enterprise Value]  low  15year	|
|	49	|	5year	|	low	|	[Enterprise Value]  low  5year	|
|	49	|	7year	|	low	|	[Enterprise Value]  low  7year	|
|	49	|	10year	|	low	|	[Enterprise Value]  low  10year	|
|	49	|	3year	|	low	|	[Enterprise Value]  low  3year	|
|	49	|	1year	|	low	|	[Enterprise Value]  low  1year	|
|	49	|	15year	|	mean	|	[Enterprise Value]  mean  15year	|
|	49	|	5year	|	mean	|	[Enterprise Value]  mean  5year	|
|	49	|	7year	|	mean	|	[Enterprise Value]  mean  7year	|
|	49	|	10year	|	mean	|	[Enterprise Value]  mean  10year	|
|	49	|	3year	|	mean	|	[Enterprise Value]  mean  3year	|
|	49	|	1year	|	mean	|	[Enterprise Value]  mean  1year	|
|	49	|	15year	|	cagr	|	[Enterprise Value]  cagr  15year	|
|	49	|	5year	|	cagr	|	[Enterprise Value]  cagr  5year	|
|	49	|	7year	|	cagr	|	[Enterprise Value]  cagr  7year	|
|	49	|	10year	|	cagr	|	[Enterprise Value]  cagr  10year	|
|	49	|	3year	|	cagr	|	[Enterprise Value]  cagr  3year	|
|	49	|	1year	|	cagr	|	[Enterprise Value]  cagr  1year	|
|	5	|	15year	|	high	|	[Revenue/share]  high  15year	|
|	5	|	5year	|	high	|	[Revenue/share]  high  5year	|
|	5	|	7year	|	high	|	[Revenue/share]  high  7year	|
|	5	|	10year	|	high	|	[Revenue/share]  high  10year	|
|	5	|	3year	|	high	|	[Revenue/share]  high  3year	|
|	5	|	1year	|	high	|	[Revenue/share]  high  1year	|
|	5	|	last	|	latest	|	[Revenue/share]  latest	|
|	5	|	15year	|	low	|	[Revenue/share]  low  15year	|
|	5	|	5year	|	low	|	[Revenue/share]  low  5year	|
|	5	|	7year	|	low	|	[Revenue/share]  low  7year	|
|	5	|	10year	|	low	|	[Revenue/share]  low  10year	|
|	5	|	3year	|	low	|	[Revenue/share]  low  3year	|
|	5	|	1year	|	low	|	[Revenue/share]  low  1year	|
|	5	|	15year	|	mean	|	[Revenue/share]  mean  15year	|
|	5	|	5year	|	mean	|	[Revenue/share]  mean  5year	|
|	5	|	7year	|	mean	|	[Revenue/share]  mean  7year	|
|	5	|	10year	|	mean	|	[Revenue/share]  mean  10year	|
|	5	|	3year	|	mean	|	[Revenue/share]  mean  3year	|
|	5	|	1year	|	mean	|	[Revenue/share]  mean  1year	|
|	5	|	15year	|	sum	|	[Revenue/share]  sum  15year	|
|	5	|	5year	|	sum	|	[Revenue/share]  sum  5year	|
|	5	|	7year	|	sum	|	[Revenue/share]  sum  7year	|
|	5	|	10year	|	sum	|	[Revenue/share]  sum  10year	|
|	5	|	3year	|	sum	|	[Revenue/share]  sum  3year	|
|	5	|	1year	|	sum	|	[Revenue/share]  sum  1year	|
|	5	|	15year	|	cagr	|	[Revenue/share]  cagr  15year	|
|	5	|	5year	|	cagr	|	[Revenue/share]  cagr  5year	|
|	5	|	7year	|	cagr	|	[Revenue/share]  cagr  7year	|
|	5	|	10year	|	cagr	|	[Revenue/share]  cagr  10year	|
|	5	|	3year	|	cagr	|	[Revenue/share]  cagr  3year	|
|	5	|	1year	|	cagr	|	[Revenue/share]  cagr  1year	|
|	50	|	15year	|	high	|	[Market Cap]  high  15year	|
|	50	|	5year	|	high	|	[Market Cap]  high  5year	|
|	50	|	7year	|	high	|	[Market Cap]  high  7year	|
|	50	|	10year	|	high	|	[Market Cap]  high  10year	|
|	50	|	3year	|	high	|	[Market Cap]  high  3year	|
|	50	|	1year	|	high	|	[Market Cap]  high  1year	|
|	50	|	last	|	latest	|	[Market Cap]  latest	|
|	50	|	15year	|	low	|	[Market Cap]  low  15year	|
|	50	|	5year	|	low	|	[Market Cap]  low  5year	|
|	50	|	7year	|	low	|	[Market Cap]  low  7year	|
|	50	|	10year	|	low	|	[Market Cap]  low  10year	|
|	50	|	3year	|	low	|	[Market Cap]  low  3year	|
|	50	|	1year	|	low	|	[Market Cap]  low  1year	|
|	50	|	15year	|	mean	|	[Market Cap]  mean  15year	|
|	50	|	5year	|	mean	|	[Market Cap]  mean  5year	|
|	50	|	7year	|	mean	|	[Market Cap]  mean  7year	|
|	50	|	10year	|	mean	|	[Market Cap]  mean  10year	|
|	50	|	3year	|	mean	|	[Market Cap]  mean  3year	|
|	50	|	1year	|	mean	|	[Market Cap]  mean  1year	|
|	50	|	15year	|	cagr	|	[Market Cap]  cagr  15year	|
|	50	|	5year	|	cagr	|	[Market Cap]  cagr  5year	|
|	50	|	7year	|	cagr	|	[Market Cap]  cagr  7year	|
|	50	|	10year	|	cagr	|	[Market Cap]  cagr  10year	|
|	50	|	3year	|	cagr	|	[Market Cap]  cagr  3year	|
|	50	|	1year	|	cagr	|	[Market Cap]  cagr  1year	|
|	51	|	15year	|	high	|	[OCF margin]  high  15year	|
|	51	|	5year	|	high	|	[OCF margin]  high  5year	|
|	51	|	7year	|	high	|	[OCF margin]  high  7year	|
|	51	|	10year	|	high	|	[OCF margin]  high  10year	|
|	51	|	3year	|	high	|	[OCF margin]  high  3year	|
|	51	|	1year	|	high	|	[OCF margin]  high  1year	|
|	51	|	last	|	latest	|	[OCF margin]  latest	|
|	51	|	15year	|	low	|	[OCF margin]  low  15year	|
|	51	|	5year	|	low	|	[OCF margin]  low  5year	|
|	51	|	7year	|	low	|	[OCF margin]  low  7year	|
|	51	|	10year	|	low	|	[OCF margin]  low  10year	|
|	51	|	3year	|	low	|	[OCF margin]  low  3year	|
|	51	|	1year	|	low	|	[OCF margin]  low  1year	|
|	51	|	15year	|	mean	|	[OCF margin]  mean  15year	|
|	51	|	5year	|	mean	|	[OCF margin]  mean  5year	|
|	51	|	7year	|	mean	|	[OCF margin]  mean  7year	|
|	51	|	10year	|	mean	|	[OCF margin]  mean  10year	|
|	51	|	3year	|	mean	|	[OCF margin]  mean  3year	|
|	51	|	1year	|	mean	|	[OCF margin]  mean  1year	|
|	51	|	15year	|	cagr	|	[OCF margin]  cagr  15year	|
|	51	|	5year	|	cagr	|	[OCF margin]  cagr  5year	|
|	51	|	7year	|	cagr	|	[OCF margin]  cagr  7year	|
|	51	|	10year	|	cagr	|	[OCF margin]  cagr  10year	|
|	51	|	3year	|	cagr	|	[OCF margin]  cagr  3year	|
|	51	|	1year	|	cagr	|	[OCF margin]  cagr  1year	|
|	53	|	15year	|	high	|	[Revenue]  high  15year	|
|	53	|	5year	|	high	|	[Revenue]  high  5year	|
|	53	|	7year	|	high	|	[Revenue]  high  7year	|
|	53	|	10year	|	high	|	[Revenue]  high  10year	|
|	53	|	3year	|	high	|	[Revenue]  high  3year	|
|	53	|	1year	|	high	|	[Revenue]  high  1year	|
|	53	|	15year	|	low	|	[Revenue]  low  15year	|
|	53	|	5year	|	low	|	[Revenue]  low  5year	|
|	53	|	7year	|	low	|	[Revenue]  low  7year	|
|	53	|	10year	|	low	|	[Revenue]  low  10year	|
|	53	|	3year	|	low	|	[Revenue]  low  3year	|
|	53	|	1year	|	low	|	[Revenue]  low  1year	|
|	53	|	last	|	latest	|	[Revenue]  latest	|
|	53	|	15year	|	mean	|	[Revenue]  mean  15year	|
|	53	|	5year	|	mean	|	[Revenue]  mean  5year	|
|	53	|	7year	|	mean	|	[Revenue]  mean  7year	|
|	53	|	10year	|	mean	|	[Revenue]  mean  10year	|
|	53	|	3year	|	mean	|	[Revenue]  mean  3year	|
|	53	|	1year	|	mean	|	[Revenue]  mean  1year	|
|	53	|	15year	|	sum	|	[Revenue]  sum  15year	|
|	53	|	5year	|	sum	|	[Revenue]  sum  5year	|
|	53	|	7year	|	sum	|	[Revenue]  sum  7year	|
|	53	|	10year	|	sum	|	[Revenue]  sum  10year	|
|	53	|	3year	|	sum	|	[Revenue]  sum  3year	|
|	53	|	1year	|	sum	|	[Revenue]  sum  1year	|
|	53	|	15year	|	cagr	|	[Revenue]  cagr  15year	|
|	53	|	5year	|	cagr	|	[Revenue]  cagr  5year	|
|	53	|	7year	|	cagr	|	[Revenue]  cagr  7year	|
|	53	|	10year	|	cagr	|	[Revenue]  cagr  10year	|
|	53	|	3year	|	cagr	|	[Revenue]  cagr  3year	|
|	53	|	1year	|	cagr	|	[Revenue]  cagr  1year	|
|	53	|	last	|	psh	|	[Revenue]  psh	|
|	54	|	15year	|	high	|	[EBITDA]  high  15year	|
|	54	|	5year	|	high	|	[EBITDA]  high  5year	|
|	54	|	7year	|	high	|	[EBITDA]  high  7year	|
|	54	|	10year	|	high	|	[EBITDA]  high  10year	|
|	54	|	3year	|	high	|	[EBITDA]  high  3year	|
|	54	|	1year	|	high	|	[EBITDA]  high  1year	|
|	54	|	15year	|	low	|	[EBITDA]  low  15year	|
|	54	|	5year	|	low	|	[EBITDA]  low  5year	|
|	54	|	7year	|	low	|	[EBITDA]  low  7year	|
|	54	|	10year	|	low	|	[EBITDA]  low  10year	|
|	54	|	3year	|	low	|	[EBITDA]  low  3year	|
|	54	|	1year	|	low	|	[EBITDA]  low  1year	|
|	54	|	last	|	latest	|	[EBITDA]  latest	|
|	54	|	last	|	quarter	|	[EBITDA]  quarter	|
|	54	|	15year	|	mean	|	[EBITDA]  mean  15year	|
|	54	|	5year	|	mean	|	[EBITDA]  mean  5year	|
|	54	|	7year	|	mean	|	[EBITDA]  mean  7year	|
|	54	|	10year	|	mean	|	[EBITDA]  mean  10year	|
|	54	|	3year	|	mean	|	[EBITDA]  mean  3year	|
|	54	|	1year	|	mean	|	[EBITDA]  mean  1year	|
|	54	|	15year	|	sum	|	[EBITDA]  sum  15year	|
|	54	|	5year	|	sum	|	[EBITDA]  sum  5year	|
|	54	|	7year	|	sum	|	[EBITDA]  sum  7year	|
|	54	|	10year	|	sum	|	[EBITDA]  sum  10year	|
|	54	|	3year	|	sum	|	[EBITDA]  sum  3year	|
|	54	|	1year	|	sum	|	[EBITDA]  sum  1year	|
|	54	|	15year	|	cagr	|	[EBITDA]  cagr  15year	|
|	54	|	5year	|	cagr	|	[EBITDA]  cagr  5year	|
|	54	|	7year	|	cagr	|	[EBITDA]  cagr  7year	|
|	54	|	10year	|	cagr	|	[EBITDA]  cagr  10year	|
|	54	|	3year	|	cagr	|	[EBITDA]  cagr  3year	|
|	54	|	1year	|	cagr	|	[EBITDA]  cagr  1year	|
|	54	|	last	|	psh	|	[EBITDA]  psh	|
|	55	|	15year	|	high	|	[EBIT Operating income]  high  15year	|
|	55	|	5year	|	high	|	[EBIT Operating income]  high  5year	|
|	55	|	7year	|	high	|	[EBIT Operating income]  high  7year	|
|	55	|	10year	|	high	|	[EBIT Operating income]  high  10year	|
|	55	|	3year	|	high	|	[EBIT Operating income]  high  3year	|
|	55	|	1year	|	high	|	[EBIT Operating income]  high  1year	|
|	55	|	15year	|	low	|	[EBIT Operating income]  low  15year	|
|	55	|	5year	|	low	|	[EBIT Operating income]  low  5year	|
|	55	|	7year	|	low	|	[EBIT Operating income]  low  7year	|
|	55	|	10year	|	low	|	[EBIT Operating income]  low  10year	|
|	55	|	3year	|	low	|	[EBIT Operating income]  low  3year	|
|	55	|	1year	|	low	|	[EBIT Operating income]  low  1year	|
|	55	|	last	|	latest	|	[EBIT Operating income]  latest	|
|	55	|	last	|	quarter	|	[EBIT Operating income]  quarter	|
|	55	|	15year	|	mean	|	[EBIT Operating income]  mean  15year	|
|	55	|	5year	|	mean	|	[EBIT Operating income]  mean  5year	|
|	55	|	7year	|	mean	|	[EBIT Operating income]  mean  7year	|
|	55	|	10year	|	mean	|	[EBIT Operating income]  mean  10year	|
|	55	|	3year	|	mean	|	[EBIT Operating income]  mean  3year	|
|	55	|	1year	|	mean	|	[EBIT Operating income]  mean  1year	|
|	55	|	15year	|	sum	|	[EBIT Operating income]  sum  15year	|
|	55	|	5year	|	sum	|	[EBIT Operating income]  sum  5year	|
|	55	|	7year	|	sum	|	[EBIT Operating income]  sum  7year	|
|	55	|	10year	|	sum	|	[EBIT Operating income]  sum  10year	|
|	55	|	3year	|	sum	|	[EBIT Operating income]  sum  3year	|
|	55	|	1year	|	sum	|	[EBIT Operating income]  sum  1year	|
|	55	|	15year	|	cagr	|	[EBIT Operating income]  cagr  15year	|
|	55	|	5year	|	cagr	|	[EBIT Operating income]  cagr  5year	|
|	55	|	7year	|	cagr	|	[EBIT Operating income]  cagr  7year	|
|	55	|	10year	|	cagr	|	[EBIT Operating income]  cagr  10year	|
|	55	|	3year	|	cagr	|	[EBIT Operating income]  cagr  3year	|
|	55	|	1year	|	cagr	|	[EBIT Operating income]  cagr  1year	|
|	55	|	last	|	psh	|	[EBIT Operating income]  psh	|
|	56	|	15year	|	high	|	[Earnings Earnings]  high  15year	|
|	56	|	5year	|	high	|	[Earnings Earnings]  high  5year	|
|	56	|	7year	|	high	|	[Earnings Earnings]  high  7year	|
|	56	|	10year	|	high	|	[Earnings Earnings]  high  10year	|
|	56	|	3year	|	high	|	[Earnings Earnings]  high  3year	|
|	56	|	1year	|	high	|	[Earnings Earnings]  high  1year	|
|	56	|	15year	|	low	|	[Earnings Earnings]  low  15year	|
|	56	|	5year	|	low	|	[Earnings]  low  5year	|
|	56	|	7year	|	low	|	[Earnings]  low  7year	|
|	56	|	10year	|	low	|	[Earnings]  low  10year	|
|	56	|	3year	|	low	|	[Earnings]  low  3year	|
|	56	|	1year	|	low	|	[Earnings]  low  1year	|
|	56	|	last	|	latest	|	[Earnings]  latest	|
|	56	|	15year	|	mean	|	[Earnings]  mean  15year	|
|	56	|	5year	|	mean	|	[Earnings]  mean  5year	|
|	56	|	7year	|	mean	|	[Earnings]  mean  7year	|
|	56	|	10year	|	mean	|	[Earnings]  mean  10year	|
|	56	|	3year	|	mean	|	[Earnings]  mean  3year	|
|	56	|	1year	|	mean	|	[Earnings]  mean  1year	|
|	56	|	15year	|	sum	|	[Earnings]  sum  15year	|
|	56	|	5year	|	sum	|	[Earnings]  sum  5year	|
|	56	|	7year	|	sum	|	[Earnings]  sum  7year	|
|	56	|	10year	|	sum	|	[Earnings]  sum  10year	|
|	56	|	3year	|	sum	|	[Earnings]  sum  3year	|
|	56	|	1year	|	sum	|	[Earnings]  sum  1year	|
|	56	|	15year	|	cagr	|	[Earnings]  cagr  15year	|
|	56	|	5year	|	cagr	|	[Earnings]  cagr  5year	|
|	56	|	7year	|	cagr	|	[Earnings]  cagr  7year	|
|	56	|	10year	|	cagr	|	[Earnings]  cagr  10year	|
|	56	|	3year	|	cagr	|	[Earnings]  cagr  3year	|
|	56	|	1year	|	cagr	|	[Earnings]  cagr  1year	|
|	56	|	last	|	psh	|	[Earnings]  psh	|
|	57	|	15year	|	high	|	[Total Assets]  high  15year	|
|	57	|	5year	|	high	|	[Total Assets]  high  5year	|
|	57	|	7year	|	high	|	[Total Assets]  high  7year	|
|	57	|	10year	|	high	|	[Total Assets]  high  10year	|
|	57	|	3year	|	high	|	[Total Assets]  high  3year	|
|	57	|	1year	|	high	|	[Total Assets]  high  1year	|
|	57	|	15year	|	low	|	[Total Assets]  low  15year	|
|	57	|	5year	|	low	|	[Total Assets]  low  5year	|
|	57	|	7year	|	low	|	[Total Assets]  low  7year	|
|	57	|	10year	|	low	|	[Total Assets]  low  10year	|
|	57	|	3year	|	low	|	[Total Assets]  low  3year	|
|	57	|	1year	|	low	|	[Total Assets]  low  1year	|
|	57	|	last	|	latest	|	[Total Assets]  latest	|
|	57	|	15year	|	mean	|	[Total Assets]  mean  15year	|
|	57	|	5year	|	mean	|	[Total Assets]  mean  5year	|
|	57	|	7year	|	mean	|	[Total Assets]  mean  7year	|
|	57	|	10year	|	mean	|	[Total Assets]  mean  10year	|
|	57	|	3year	|	mean	|	[Total Assets]  mean  3year	|
|	57	|	1year	|	mean	|	[Total Assets]  mean  1year	|
|	57	|	15year	|	sum	|	[Total Assets]  sum  15year	|
|	57	|	5year	|	sum	|	[Total Assets]  sum  5year	|
|	57	|	7year	|	sum	|	[Total Assets]  sum  7year	|
|	57	|	10year	|	sum	|	[Total Assets]  sum  10year	|
|	57	|	3year	|	sum	|	[Total Assets]  sum  3year	|
|	57	|	1year	|	sum	|	[Total Assets]  sum  1year	|
|	57	|	15year	|	cagr	|	[Total Assets]  cagr  15year	|
|	57	|	5year	|	cagr	|	[Total Assets]  cagr  5year	|
|	57	|	7year	|	cagr	|	[Total Assets]  cagr  7year	|
|	57	|	10year	|	cagr	|	[Total Assets]  cagr  10year	|
|	57	|	3year	|	cagr	|	[Total Assets]  cagr  3year	|
|	57	|	1year	|	cagr	|	[Total Assets]  cagr  1year	|
|	57	|	last	|	psh	|	[Total Assets]  psh	|
|	58	|	15year	|	high	|	[Total Equity ]  high  15year	|
|	58	|	5year	|	high	|	[Total Equity ]  high  5year	|
|	58	|	7year	|	high	|	[Total Equity ]  high  7year	|
|	58	|	10year	|	high	|	[Total Equity ]  high  10year	|
|	58	|	3year	|	high	|	[Total Equity ]  high  3year	|
|	58	|	1year	|	high	|	[Total Equity ]  high  1year	|
|	58	|	15year	|	low	|	[Total Equity ]  low  15year	|
|	58	|	5year	|	low	|	[Total Equity ]  low  5year	|
|	58	|	7year	|	low	|	[Total Equity ]  low  7year	|
|	58	|	10year	|	low	|	[Total Equity ]  low  10year	|
|	58	|	3year	|	low	|	[Total Equity ]  low  3year	|
|	58	|	1year	|	low	|	[Total Equity ]  low  1year	|
|	58	|	last	|	latest	|	[Total Equity ]  latest	|
|	58	|	15year	|	mean	|	[Total Equity ]  mean  15year	|
|	58	|	5year	|	mean	|	[Total Equity ]  mean  5year	|
|	58	|	7year	|	mean	|	[Total Equity ]  mean  7year	|
|	58	|	10year	|	mean	|	[Total Equity ]  mean  10year	|
|	58	|	3year	|	mean	|	[Total Equity ]  mean  3year	|
|	58	|	1year	|	mean	|	[Total Equity ]  mean  1year	|
|	58	|	15year	|	sum	|	[Total Equity ]  sum  15year	|
|	58	|	5year	|	sum	|	[Total Equity ]  sum  5year	|
|	58	|	7year	|	sum	|	[Total Equity ]  sum  7year	|
|	58	|	10year	|	sum	|	[Total Equity ]  sum  10year	|
|	58	|	3year	|	sum	|	[Total Equity ]  sum  3year	|
|	58	|	1year	|	sum	|	[Total Equity ]  sum  1year	|
|	58	|	15year	|	cagr	|	[Total Equity ]  cagr  15year	|
|	58	|	5year	|	cagr	|	[Total Equity ]  cagr  5year	|
|	58	|	7year	|	cagr	|	[Total Equity ]  cagr  7year	|
|	58	|	10year	|	cagr	|	[Total Equity ]  cagr  10year	|
|	58	|	3year	|	cagr	|	[Total Equity ]  cagr  3year	|
|	58	|	1year	|	cagr	|	[Total Equity ]  cagr  1year	|
|	58	|	last	|	psh	|	[Total Equity ]  psh	|
|	6	|	15year	|	high	|	[Earnings/share]  high  15year	|
|	6	|	5year	|	high	|	[Earnings/share]  high  5year	|
|	6	|	7year	|	high	|	[Earnings/share]  high  7year	|
|	6	|	10year	|	high	|	[Earnings/share]  high  10year	|
|	6	|	3year	|	high	|	[Earnings/share]  high  3year	|
|	6	|	1year	|	high	|	[Earnings/share]  high  1year	|
|	6	|	last	|	latest	|	[Earnings/share]  latest	|
|	6	|	15year	|	low	|	[Earnings/share]  low  15year	|
|	6	|	5year	|	low	|	[Earnings/share]  low  5year	|
|	6	|	7year	|	low	|	[Earnings/share]  low  7year	|
|	6	|	10year	|	low	|	[Earnings/share]  low  10year	|
|	6	|	3year	|	low	|	[Earnings/share]  low  3year	|
|	6	|	1year	|	low	|	[Earnings/share]  low  1year	|
|	6	|	15year	|	mean	|	[Earnings/share]  mean  15year	|
|	6	|	5year	|	mean	|	[Earnings/share]  mean  5year	|
|	6	|	7year	|	mean	|	[Earnings/share]  mean  7year	|
|	6	|	10year	|	mean	|	[Earnings/share]  mean  10year	|
|	6	|	3year	|	mean	|	[Earnings/share]  mean  3year	|
|	6	|	1year	|	mean	|	[Earnings/share]  mean  1year	|
|	6	|	15year	|	sum	|	[Earnings/share]  sum  15year	|
|	6	|	5year	|	sum	|	[Earnings/share]  sum  5year	|
|	6	|	7year	|	sum	|	[Earnings/share]  sum  7year	|
|	6	|	10year	|	sum	|	[Earnings/share]  sum  10year	|
|	6	|	3year	|	sum	|	[Earnings/share]  sum  3year	|
|	6	|	1year	|	sum	|	[Earnings/share]  sum  1year	|
|	6	|	15year	|	cagr	|	[Earnings/share]  cagr  15year	|
|	6	|	5year	|	cagr	|	[Earnings/share]  cagr  5year	|
|	6	|	7year	|	cagr	|	[Earnings/share]  cagr  7year	|
|	6	|	10year	|	cagr	|	[Earnings/share]  cagr  10year	|
|	6	|	3year	|	cagr	|	[Earnings/share]  cagr  3year	|
|	6	|	1year	|	cagr	|	[Earnings/share]  cagr  1year	|
|	60	|	15year	|	high	|	[Net Debt]  high  15year	|
|	60	|	5year	|	high	|	[Net Debt]  high  5year	|
|	60	|	7year	|	high	|	[Net Debt]  high  7year	|
|	60	|	10year	|	high	|	[Net Debt]  high  10year	|
|	60	|	3year	|	high	|	[Net Debt]  high  3year	|
|	60	|	1year	|	high	|	[Net Debt]  high  1year	|
|	60	|	15year	|	low	|	[Net Debt]  low  15year	|
|	60	|	5year	|	low	|	[Net Debt]  low  5year	|
|	60	|	7year	|	low	|	[Net Debt]  low  7year	|
|	60	|	10year	|	low	|	[Net Debt]  low  10year	|
|	60	|	3year	|	low	|	[Net Debt]  low  3year	|
|	60	|	1year	|	low	|	[Net Debt]  low  1year	|
|	60	|	last	|	latest	|	[Net Debt]  latest	|
|	60	|	last	|	quarter	|	[Net Debt]  quarter	|
|	60	|	15year	|	mean	|	[Net Debt]  mean  15year	|
|	60	|	5year	|	mean	|	[Net Debt]  mean  5year	|
|	60	|	7year	|	mean	|	[Net Debt]  mean  7year	|
|	60	|	10year	|	mean	|	[Net Debt]  mean  10year	|
|	60	|	3year	|	mean	|	[Net Debt]  mean  3year	|
|	60	|	1year	|	mean	|	[Net Debt]  mean  1year	|
|	60	|	15year	|	sum	|	[Net Debt]  sum  15year	|
|	60	|	5year	|	sum	|	[Net Debt]  sum  5year	|
|	60	|	7year	|	sum	|	[Net Debt]  sum  7year	|
|	60	|	10year	|	sum	|	[Net Debt]  sum  10year	|
|	60	|	3year	|	sum	|	[Net Debt]  sum  3year	|
|	60	|	1year	|	sum	|	[Net Debt]  sum  1year	|
|	60	|	15year	|	cagr	|	[Net Debt]  cagr  15year	|
|	60	|	5year	|	cagr	|	[Net Debt]  cagr  5year	|
|	60	|	7year	|	cagr	|	[Net Debt]  cagr  7year	|
|	60	|	10year	|	cagr	|	[Net Debt]  cagr  10year	|
|	60	|	3year	|	cagr	|	[Net Debt]  cagr  3year	|
|	60	|	1year	|	cagr	|	[Net Debt]  cagr  1year	|
|	60	|	last	|	psh	|	[Net Debt]  psh	|
|	61	|	15year	|	high	|	[Number of Shares]  high  15year	|
|	61	|	5year	|	high	|	[Number of Shares]  high  5year	|
|	61	|	7year	|	high	|	[Number of Shares]  high  7year	|
|	61	|	10year	|	high	|	[Number of Shares]  high  10year	|
|	61	|	3year	|	high	|	[Number of Shares]  high  3year	|
|	61	|	1year	|	high	|	[Number of Shares]  high  1year	|
|	61	|	last	|	latest	|	[Number of Shares]  latest	|
|	61	|	15year	|	low	|	[Number of Shares]  low  15year	|
|	61	|	5year	|	low	|	[Number of Shares]  low  5year	|
|	61	|	7year	|	low	|	[Number of Shares]  low  7year	|
|	61	|	10year	|	low	|	[Number of Shares]  low  10year	|
|	61	|	3year	|	low	|	[Number of Shares]  low  3year	|
|	61	|	1year	|	low	|	[Number of Shares]  low  1year	|
|	61	|	15year	|	mean	|	[Number of Shares]  mean  15year	|
|	61	|	5year	|	mean	|	[Number of Shares]  mean  5year	|
|	61	|	7year	|	mean	|	[Number of Shares]  mean  7year	|
|	61	|	10year	|	mean	|	[Number of Shares]  mean  10year	|
|	61	|	3year	|	mean	|	[Number of Shares]  mean  3year	|
|	61	|	1year	|	mean	|	[Number of Shares]  mean  1year	|
|	61	|	15year	|	cagr	|	[Number of Shares]  cagr  15year	|
|	61	|	5year	|	cagr	|	[Number of Shares]  cagr  5year	|
|	61	|	7year	|	cagr	|	[Number of Shares]  cagr  7year	|
|	61	|	10year	|	cagr	|	[Number of Shares]  cagr  10year	|
|	61	|	3year	|	cagr	|	[Number of Shares]  cagr  3year	|
|	61	|	1year	|	cagr	|	[Number of Shares]  cagr  1year	|
|	62	|	15year	|	high	|	[Operating Cash Flow]  high  15year	|
|	62	|	5year	|	high	|	[Operating Cash Flow]  high  5year	|
|	62	|	7year	|	high	|	[Operating Cash Flow]  high  7year	|
|	62	|	10year	|	high	|	[Operating Cash Flow]  high  10year	|
|	62	|	3year	|	high	|	[Operating Cash Flow]  high  3year	|
|	62	|	1year	|	high	|	[Operating Cash Flow]  high  1year	|
|	62	|	15year	|	low	|	[Operating Cash Flow]  low  15year	|
|	62	|	5year	|	low	|	[Operating Cash Flow]  low  5year	|
|	62	|	7year	|	low	|	[Operating Cash Flow]  low  7year	|
|	62	|	10year	|	low	|	[Operating Cash Flow]  low  10year	|
|	62	|	3year	|	low	|	[Operating Cash Flow]  low  3year	|
|	62	|	1year	|	low	|	[Operating Cash Flow]  low  1year	|
|	62	|	last	|	latest	|	[Operating Cash Flow]  latest	|
|	62	|	15year	|	mean	|	[Operating Cash Flow]  mean  15year	|
|	62	|	5year	|	mean	|	[Operating Cash Flow]  mean  5year	|
|	62	|	7year	|	mean	|	[Operating Cash Flow]  mean  7year	|
|	62	|	10year	|	mean	|	[Operating Cash Flow]  mean  10year	|
|	62	|	3year	|	mean	|	[Operating Cash Flow]  mean  3year	|
|	62	|	1year	|	mean	|	[Operating Cash Flow]  mean  1year	|
|	62	|	15year	|	sum	|	[Operating Cash Flow]  sum  15year	|
|	62	|	5year	|	sum	|	[Operating Cash Flow]  sum  5year	|
|	62	|	7year	|	sum	|	[Operating Cash Flow]  sum  7year	|
|	62	|	10year	|	sum	|	[Operating Cash Flow]  sum  10year	|
|	62	|	3year	|	sum	|	[Operating Cash Flow]  sum  3year	|
|	62	|	1year	|	sum	|	[Operating Cash Flow]  sum  1year	|
|	62	|	15year	|	cagr	|	[Operating Cash Flow]  cagr  15year	|
|	62	|	5year	|	cagr	|	[Operating Cash Flow]  cagr  5year	|
|	62	|	7year	|	cagr	|	[Operating Cash Flow]  cagr  7year	|
|	62	|	10year	|	cagr	|	[Operating Cash Flow]  cagr  10year	|
|	62	|	3year	|	cagr	|	[Operating Cash Flow]  cagr  3year	|
|	62	|	1year	|	cagr	|	[Operating Cash Flow]  cagr  1year	|
|	62	|	last	|	psh	|	[Operating Cash Flow]  psh	|
|	63	|	15year	|	high	|	[Free Cash Flow]  high  15year	|
|	63	|	5year	|	high	|	[Free Cash Flow]  high  5year	|
|	63	|	7year	|	high	|	[Free Cash Flow]  high  7year	|
|	63	|	10year	|	high	|	[Free Cash Flow]  high  10year	|
|	63	|	3year	|	high	|	[Free Cash Flow]  high  3year	|
|	63	|	1year	|	high	|	[Free Cash Flow]  high  1year	|
|	63	|	15year	|	low	|	[Free Cash Flow]  low  15year	|
|	63	|	5year	|	low	|	[Free Cash Flow]  low  5year	|
|	63	|	7year	|	low	|	[Free Cash Flow]  low  7year	|
|	63	|	10year	|	low	|	[Free Cash Flow]  low  10year	|
|	63	|	3year	|	low	|	[Free Cash Flow]  low  3year	|
|	63	|	1year	|	low	|	[Free Cash Flow]  low  1year	|
|	63	|	last	|	latest	|	[Free Cash Flow]  latest	|
|	63	|	15year	|	mean	|	[Free Cash Flow]  mean  15year	|
|	63	|	5year	|	mean	|	[Free Cash Flow]  mean  5year	|
|	63	|	7year	|	mean	|	[Free Cash Flow]  mean  7year	|
|	63	|	10year	|	mean	|	[Free Cash Flow]  mean  10year	|
|	63	|	3year	|	mean	|	[Free Cash Flow]  mean  3year	|
|	63	|	1year	|	mean	|	[Free Cash Flow]  mean  1year	|
|	63	|	15year	|	sum	|	[Free Cash Flow]  sum  15year	|
|	63	|	5year	|	sum	|	[Free Cash Flow]  sum  5year	|
|	63	|	7year	|	sum	|	[Free Cash Flow]  sum  7year	|
|	63	|	10year	|	sum	|	[Free Cash Flow]  sum  10year	|
|	63	|	3year	|	sum	|	[Free Cash Flow]  sum  3year	|
|	63	|	1year	|	sum	|	[Free Cash Flow]  sum  1year	|
|	63	|	15year	|	cagr	|	[Free Cash Flow]  cagr  15year	|
|	63	|	5year	|	cagr	|	[Free Cash Flow]  cagr  5year	|
|	63	|	7year	|	cagr	|	[Free Cash Flow]  cagr  7year	|
|	63	|	10year	|	cagr	|	[Free Cash Flow]  cagr  10year	|
|	63	|	3year	|	cagr	|	[Free Cash Flow]  cagr  3year	|
|	63	|	1year	|	cagr	|	[Free Cash Flow]  cagr  1year	|
|	63	|	last	|	psh	|	[Free Cash Flow]  psh	|
|	64	|	15year	|	high	|	[Capex]  high  15year	|
|	64	|	5year	|	high	|	[Capex]  high  5year	|
|	64	|	7year	|	high	|	[Capex]  high  7year	|
|	64	|	10year	|	high	|	[Capex]  high  10year	|
|	64	|	3year	|	high	|	[Capex]  high  3year	|
|	64	|	1year	|	high	|	[Capex]  high  1year	|
|	64	|	15year	|	low	|	[Capex]  low  15year	|
|	64	|	5year	|	low	|	[Capex]  low  5year	|
|	64	|	7year	|	low	|	[Capex]  low  7year	|
|	64	|	10year	|	low	|	[Capex]  low  10year	|
|	64	|	3year	|	low	|	[Capex]  low  3year	|
|	64	|	1year	|	low	|	[Capex]  low  1year	|
|	64	|	last	|	latest	|	[Capex]  latest	|
|	64	|	15year	|	mean	|	[Capex]  mean  15year	|
|	64	|	5year	|	mean	|	[Capex]  mean  5year	|
|	64	|	7year	|	mean	|	[Capex]  mean  7year	|
|	64	|	10year	|	mean	|	[Capex]  mean  10year	|
|	64	|	3year	|	mean	|	[Capex]  mean  3year	|
|	64	|	1year	|	mean	|	[Capex]  mean  1year	|
|	64	|	15year	|	sum	|	[Capex]  sum  15year	|
|	64	|	5year	|	sum	|	[Capex]  sum  5year	|
|	64	|	7year	|	sum	|	[Capex]  sum  7year	|
|	64	|	10year	|	sum	|	[Capex]  sum  10year	|
|	64	|	3year	|	sum	|	[Capex]  sum  3year	|
|	64	|	1year	|	sum	|	[Capex]  sum  1year	|
|	64	|	15year	|	cagr	|	[Capex]  cagr  15year	|
|	64	|	5year	|	cagr	|	[Capex]  cagr  5year	|
|	64	|	7year	|	cagr	|	[Capex]  cagr  7year	|
|	64	|	10year	|	cagr	|	[Capex]  cagr  10year	|
|	64	|	3year	|	cagr	|	[Capex]  cagr  3year	|
|	64	|	1year	|	cagr	|	[Capex]  cagr  1year	|
|	64	|	last	|	psh	|	[Capex]  psh	|
|	65	|	15year	|	high	|	[Cash flow for the year]  high  15year	|
|	65	|	5year	|	high	|	[Cash flow for the year]  high  5year	|
|	65	|	7year	|	high	|	[Cash flow for the year]  high  7year	|
|	65	|	10year	|	high	|	[Cash flow for the year]  high  10year	|
|	65	|	3year	|	high	|	[Cash flow for the year]  high  3year	|
|	65	|	1year	|	high	|	[Cash flow for the year]  high  1year	|
|	65	|	15year	|	low	|	[Cash flow for the year]  low  15year	|
|	65	|	5year	|	low	|	[Cash flow for the year]  low  5year	|
|	65	|	7year	|	low	|	[Cash flow for the year]  low  7year	|
|	65	|	10year	|	low	|	[Cash flow for the year]  low  10year	|
|	65	|	3year	|	low	|	[Cash flow for the year]  low  3year	|
|	65	|	1year	|	low	|	[Cash flow for the year]  low  1year	|
|	65	|	last	|	latest	|	[Cash flow for the year]  latest	|
|	65	|	15year	|	mean	|	[Cash flow for the year]  mean  15year	|
|	65	|	5year	|	mean	|	[Cash flow for the year]  mean  5year	|
|	65	|	7year	|	mean	|	[Cash flow for the year]  mean  7year	|
|	65	|	10year	|	mean	|	[Cash flow for the year]  mean  10year	|
|	65	|	3year	|	mean	|	[Cash flow for the year]  mean  3year	|
|	65	|	1year	|	mean	|	[Cash flow for the year]  mean  1year	|
|	65	|	15year	|	sum	|	[Cash flow for the year]  sum  15year	|
|	65	|	5year	|	sum	|	[Cash flow for the year]  sum  5year	|
|	65	|	7year	|	sum	|	[Cash flow for the year]  sum  7year	|
|	65	|	10year	|	sum	|	[Cash flow for the year]  sum  10year	|
|	65	|	3year	|	sum	|	[Cash flow for the year]  sum  3year	|
|	65	|	1year	|	sum	|	[Cash flow for the year]  sum  1year	|
|	65	|	15year	|	cagr	|	[Cash flow for the year]  cagr  15year	|
|	65	|	5year	|	cagr	|	[Cash flow for the year]  cagr  5year	|
|	65	|	7year	|	cagr	|	[Cash flow for the year]  cagr  7year	|
|	65	|	10year	|	cagr	|	[Cash flow for the year]  cagr  10year	|
|	65	|	3year	|	cagr	|	[Cash flow for the year]  cagr  3year	|
|	65	|	1year	|	cagr	|	[Cash flow for the year]  cagr  1year	|
|	65	|	last	|	psh	|	[Cash flow for the year]  psh	|
|	66	|	15year	|	high	|	[Ordinary Dividend]  high  15year	|
|	66	|	5year	|	high	|	[Ordinary Dividend]  high  5year	|
|	66	|	7year	|	high	|	[Ordinary Dividend]  high  7year	|
|	66	|	10year	|	high	|	[Ordinary Dividend]  high  10year	|
|	66	|	3year	|	high	|	[Ordinary Dividend]  high  3year	|
|	66	|	1year	|	high	|	[Ordinary Dividend]  high  1year	|
|	66	|	last	|	latest	|	[Ordinary Dividend]  latest	|
|	66	|	15year	|	low	|	[Ordinary Dividend]  low  15year	|
|	66	|	5year	|	low	|	[Ordinary Dividend]  low  5year	|
|	66	|	7year	|	low	|	[Ordinary Dividend]  low  7year	|
|	66	|	10year	|	low	|	[Ordinary Dividend]  low  10year	|
|	66	|	3year	|	low	|	[Ordinary Dividend]  low  3year	|
|	66	|	1year	|	low	|	[Ordinary Dividend]  low  1year	|
|	66	|	15year	|	mean	|	[Ordinary Dividend]  mean  15year	|
|	66	|	5year	|	mean	|	[Ordinary Dividend]  mean  5year	|
|	66	|	7year	|	mean	|	[Ordinary Dividend]  mean  7year	|
|	66	|	10year	|	mean	|	[Ordinary Dividend]  mean  10year	|
|	66	|	3year	|	mean	|	[Ordinary Dividend]  mean  3year	|
|	66	|	1year	|	mean	|	[Ordinary Dividend]  mean  1year	|
|	66	|	15year	|	sum	|	[Ordinary Dividend]  sum  15year	|
|	66	|	5year	|	sum	|	[Ordinary Dividend]  sum  5year	|
|	66	|	7year	|	sum	|	[Ordinary Dividend]  sum  7year	|
|	66	|	10year	|	sum	|	[Ordinary Dividend]  sum  10year	|
|	66	|	3year	|	sum	|	[Ordinary Dividend]  sum  3year	|
|	66	|	1year	|	sum	|	[Ordinary Dividend]  sum  1year	|
|	66	|	15year	|	cagr	|	[Ordinary Dividend]  cagr  15year	|
|	66	|	5year	|	cagr	|	[Ordinary Dividend]  cagr  5year	|
|	66	|	7year	|	cagr	|	[Ordinary Dividend]  cagr  7year	|
|	66	|	10year	|	cagr	|	[Ordinary Dividend]  cagr  10year	|
|	66	|	3year	|	cagr	|	[Ordinary Dividend]  cagr  3year	|
|	66	|	1year	|	cagr	|	[Ordinary Dividend]  cagr  1year	|
|	7	|	15year	|	high	|	[Dividend]  high  15year	|
|	7	|	5year	|	high	|	[Dividend]  high  5year	|
|	7	|	7year	|	high	|	[Dividend]  high  7year	|
|	7	|	10year	|	high	|	[Dividend]  high  10year	|
|	7	|	3year	|	high	|	[Dividend]  high  3year	|
|	7	|	1year	|	high	|	[Dividend]  high  1year	|
|	7	|	last	|	latest	|	[Dividend]  latest	|
|	7	|	15year	|	low	|	[Dividend]  low  15year	|
|	7	|	5year	|	low	|	[Dividend]  low  5year	|
|	7	|	7year	|	low	|	[Dividend]  low  7year	|
|	7	|	10year	|	low	|	[Dividend]  low  10year	|
|	7	|	3year	|	low	|	[Dividend]  low  3year	|
|	7	|	1year	|	low	|	[Dividend]  low  1year	|
|	7	|	15year	|	mean	|	[Dividend]  mean  15year	|
|	7	|	5year	|	mean	|	[Dividend]  mean  5year	|
|	7	|	7year	|	mean	|	[Dividend]  mean  7year	|
|	7	|	10year	|	mean	|	[Dividend]  mean  10year	|
|	7	|	3year	|	mean	|	[Dividend]  mean  3year	|
|	7	|	1year	|	mean	|	[Dividend]  mean  1year	|
|	7	|	15year	|	sum	|	[Dividend]  sum  15year	|
|	7	|	5year	|	sum	|	[Dividend]  sum  5year	|
|	7	|	7year	|	sum	|	[Dividend]  sum  7year	|
|	7	|	10year	|	sum	|	[Dividend]  sum  10year	|
|	7	|	3year	|	sum	|	[Dividend]  sum  3year	|
|	7	|	1year	|	sum	|	[Dividend]  sum  1year	|
|	7	|	15year	|	cagr	|	[Dividend]  cagr  15year	|
|	7	|	5year	|	cagr	|	[Dividend]  cagr  5year	|
|	7	|	7year	|	cagr	|	[Dividend]  cagr  7year	|
|	7	|	10year	|	cagr	|	[Dividend]  cagr  10year	|
|	7	|	3year	|	cagr	|	[Dividend]  cagr  3year	|
|	7	|	1year	|	cagr	|	[Dividend]  cagr  1year	|
|	74	|	15year	|	high	|	[P/EBITDA]  high  15year	|
|	74	|	5year	|	high	|	[P/EBITDA]  high  5year	|
|	74	|	7year	|	high	|	[P/EBITDA]  high  7year	|
|	74	|	10year	|	high	|	[P/EBITDA]  high  10year	|
|	74	|	3year	|	high	|	[P/EBITDA]  high  3year	|
|	74	|	1year	|	high	|	[P/EBITDA]  high  1year	|
|	74	|	last	|	latest	|	[P/EBITDA]  latest	|
|	74	|	15year	|	low	|	[P/EBITDA]  low  15year	|
|	74	|	5year	|	low	|	[P/EBITDA]  low  5year	|
|	74	|	7year	|	low	|	[P/EBITDA]  low  7year	|
|	74	|	10year	|	low	|	[P/EBITDA]  low  10year	|
|	74	|	3year	|	low	|	[P/EBITDA]  low  3year	|
|	74	|	1year	|	low	|	[P/EBITDA]  low  1year	|
|	74	|	15year	|	mean	|	[P/EBITDA]  mean  15year	|
|	74	|	5year	|	mean	|	[P/EBITDA]  mean  5year	|
|	74	|	7year	|	mean	|	[P/EBITDA]  mean  7year	|
|	74	|	10year	|	mean	|	[P/EBITDA]  mean  10year	|
|	74	|	3year	|	mean	|	[P/EBITDA]  mean  3year	|
|	74	|	1year	|	mean	|	[P/EBITDA]  mean  1year	|
|	74	|	15year	|	cagr	|	[P/EBITDA]  cagr  15year	|
|	74	|	5year	|	cagr	|	[P/EBITDA]  cagr  5year	|
|	74	|	7year	|	cagr	|	[P/EBITDA]  cagr  7year	|
|	74	|	10year	|	cagr	|	[P/EBITDA]  cagr  10year	|
|	74	|	3year	|	cagr	|	[P/EBITDA]  cagr  3year	|
|	74	|	1year	|	cagr	|	[P/EBITDA]  cagr  1year	|
|	75	|	15year	|	high	|	[P/EBIT]  high  15year	|
|	75	|	5year	|	high	|	[P/EBIT]  high  5year	|
|	75	|	7year	|	high	|	[P/EBIT]  high  7year	|
|	75	|	10year	|	high	|	[P/EBIT]  high  10year	|
|	75	|	3year	|	high	|	[P/EBIT]  high  3year	|
|	75	|	1year	|	high	|	[P/EBIT]  high  1year	|
|	75	|	last	|	latest	|	[P/EBIT]  latest	|
|	75	|	15year	|	low	|	[P/EBIT]  low  15year	|
|	75	|	5year	|	low	|	[P/EBIT]  low  5year	|
|	75	|	7year	|	low	|	[P/EBIT]  low  7year	|
|	75	|	10year	|	low	|	[P/EBIT]  low  10year	|
|	75	|	3year	|	low	|	[P/EBIT]  low  3year	|
|	75	|	1year	|	low	|	[P/EBIT]  low  1year	|
|	75	|	15year	|	mean	|	[P/EBIT]  mean  15year	|
|	75	|	5year	|	mean	|	[P/EBIT]  mean  5year	|
|	75	|	7year	|	mean	|	[P/EBIT]  mean  7year	|
|	75	|	10year	|	mean	|	[P/EBIT]  mean  10year	|
|	75	|	3year	|	mean	|	[P/EBIT]  mean  3year	|
|	75	|	1year	|	mean	|	[P/EBIT]  mean  1year	|
|	75	|	15year	|	cagr	|	[P/EBIT]  cagr  15year	|
|	75	|	5year	|	cagr	|	[P/EBIT]  cagr  5year	|
|	75	|	7year	|	cagr	|	[P/EBIT]  cagr  7year	|
|	75	|	10year	|	cagr	|	[P/EBIT]  cagr  10year	|
|	75	|	3year	|	cagr	|	[P/EBIT]  cagr  3year	|
|	75	|	1year	|	cagr	|	[P/EBIT]  cagr  1year	|
|	76	|	15year	|	high	|	[P/FCF]  high  15year	|
|	76	|	5year	|	high	|	[P/FCF]  high  5year	|
|	76	|	7year	|	high	|	[P/FCF]  high  7year	|
|	76	|	10year	|	high	|	[P/FCF]  high  10year	|
|	76	|	3year	|	high	|	[P/FCF]  high  3year	|
|	76	|	1year	|	high	|	[P/FCF]  high  1year	|
|	76	|	last	|	latest	|	[P/FCF]  latest	|
|	76	|	15year	|	low	|	[P/FCF]  low  15year	|
|	76	|	5year	|	low	|	[P/FCF]  low  5year	|
|	76	|	7year	|	low	|	[P/FCF]  low  7year	|
|	76	|	10year	|	low	|	[P/FCF]  low  10year	|
|	76	|	3year	|	low	|	[P/FCF]  low  3year	|
|	76	|	1year	|	low	|	[P/FCF]  low  1year	|
|	76	|	15year	|	mean	|	[P/FCF]  mean  15year	|
|	76	|	5year	|	mean	|	[P/FCF]  mean  5year	|
|	76	|	7year	|	mean	|	[P/FCF]  mean  7year	|
|	76	|	10year	|	mean	|	[P/FCF]  mean  10year	|
|	76	|	3year	|	mean	|	[P/FCF]  mean  3year	|
|	76	|	1year	|	mean	|	[P/FCF]  mean  1year	|
|	76	|	15year	|	cagr	|	[P/FCF]  cagr  15year	|
|	76	|	5year	|	cagr	|	[P/FCF]  cagr  5year	|
|	76	|	7year	|	cagr	|	[P/FCF]  cagr  7year	|
|	76	|	10year	|	cagr	|	[P/FCF]  cagr  10year	|
|	76	|	3year	|	cagr	|	[P/FCF]  cagr  3year	|
|	76	|	1year	|	cagr	|	[P/FCF]  cagr  1year	|
|	78	|	15year	|	high	|	[EV/OCF]  high  15year	|
|	78	|	5year	|	high	|	[EV/OCF]  high  5year	|
|	78	|	7year	|	high	|	[EV/OCF]  high  7year	|
|	78	|	10year	|	high	|	[EV/OCF]  high  10year	|
|	78	|	3year	|	high	|	[EV/OCF]  high  3year	|
|	78	|	1year	|	high	|	[EV/OCF]  high  1year	|
|	78	|	last	|	latest	|	[EV/OCF]  latest	|
|	78	|	15year	|	low	|	[EV/OCF]  low  15year	|
|	78	|	5year	|	low	|	[EV/OCF]  low  5year	|
|	78	|	7year	|	low	|	[EV/OCF]  low  7year	|
|	78	|	10year	|	low	|	[EV/OCF]  low  10year	|
|	78	|	3year	|	low	|	[EV/OCF]  low  3year	|
|	78	|	1year	|	low	|	[EV/OCF]  low  1year	|
|	78	|	15year	|	mean	|	[EV/OCF]  mean  15year	|
|	78	|	5year	|	mean	|	[EV/OCF]  mean  5year	|
|	78	|	7year	|	mean	|	[EV/OCF]  mean  7year	|
|	78	|	10year	|	mean	|	[EV/OCF]  mean  10year	|
|	78	|	3year	|	mean	|	[EV/OCF]  mean  3year	|
|	78	|	1year	|	mean	|	[EV/OCF]  mean  1year	|
|	78	|	15year	|	cagr	|	[EV/OCF]  cagr  15year	|
|	78	|	5year	|	cagr	|	[EV/OCF]  cagr  5year	|
|	78	|	7year	|	cagr	|	[EV/OCF]  cagr  7year	|
|	78	|	10year	|	cagr	|	[EV/OCF]  cagr  10year	|
|	78	|	3year	|	cagr	|	[EV/OCF]  cagr  3year	|
|	78	|	1year	|	cagr	|	[EV/OCF]  cagr  1year	|
|	8	|	15year	|	high	|	[Book value/share]  high  15year	|
|	8	|	5year	|	high	|	[Book value/share]  high  5year	|
|	8	|	7year	|	high	|	[Book value/share]  high  7year	|
|	8	|	10year	|	high	|	[Book value/share]  high  10year	|
|	8	|	3year	|	high	|	[Book value/share]  high  3year	|
|	8	|	1year	|	high	|	[Book value/share]  high  1year	|
|	8	|	last	|	latest	|	[Book value/share]  latest	|
|	8	|	15year	|	low	|	[Book value/share]  low  15year	|
|	8	|	5year	|	low	|	[Book value/share]  low  5year	|
|	8	|	7year	|	low	|	[Book value/share]  low  7year	|
|	8	|	10year	|	low	|	[Book value/share]  low  10year	|
|	8	|	3year	|	low	|	[Book value/share]  low  3year	|
|	8	|	1year	|	low	|	[Book value/share]  low  1year	|
|	8	|	15year	|	mean	|	[Book value/share]  mean  15year	|
|	8	|	5year	|	mean	|	[Book value/share]  mean  5year	|
|	8	|	7year	|	mean	|	[Book value/share]  mean  7year	|
|	8	|	10year	|	mean	|	[Book value/share]  mean  10year	|
|	8	|	3year	|	mean	|	[Book value/share]  mean  3year	|
|	8	|	1year	|	mean	|	[Book value/share]  mean  1year	|
|	8	|	15year	|	sum	|	[Book value/share]  sum  15year	|
|	8	|	5year	|	sum	|	[Book value/share]  sum  5year	|
|	8	|	7year	|	sum	|	[Book value/share]  sum  7year	|
|	8	|	10year	|	sum	|	[Book value/share]  sum  10year	|
|	8	|	3year	|	sum	|	[Book value/share]  sum  3year	|
|	8	|	1year	|	sum	|	[Book value/share]  sum  1year	|
|	8	|	15year	|	cagr	|	[Book value/share]  cagr  15year	|
|	8	|	5year	|	cagr	|	[Book value/share]  cagr  5year	|
|	8	|	7year	|	cagr	|	[Book value/share]  cagr  7year	|
|	8	|	10year	|	cagr	|	[Book value/share]  cagr  10year	|
|	8	|	3year	|	cagr	|	[Book value/share]  cagr  3year	|
|	8	|	1year	|	cagr	|	[Book value/share]  cagr  1year	|
|	9	|	15year	|	high	|	[P/(E)x]  high  15year	|
|	9	|	5year	|	high	|	[P/(E)x]  high  5year	|
|	9	|	7year	|	high	|	[P/(E)x]  high  7year	|
|	9	|	10year	|	high	|	[P/(E)x]  high  10year	|
|	9	|	3year	|	high	|	[P/(E)x]  high  3year	|
|	9	|	last	|	latest	|	[P/(E)x]  latest	|
|	9	|	15year	|	low	|	[P/(E)x]  low  15year	|
|	9	|	5year	|	low	|	[P/(E)x]  low  5year	|
|	9	|	7year	|	low	|	[P/(E)x]  low  7year	|
|	9	|	10year	|	low	|	[P/(E)x]  low  10year	|
|	9	|	3year	|	low	|	[P/(E)x]  low  3year	|
|	9	|	15year	|	mean	|	[P/(E)x]  mean  15year	|
|	9	|	5year	|	mean	|	[P/(E)x]  mean  5year	|
|	9	|	7year	|	mean	|	[P/(E)x]  mean  7year	|
|	9	|	10year	|	mean	|	[P/(E)x]  mean  10year	|
|	9	|	3year	|	mean	|	[P/(E)x]  mean  3year	|
|	92	|	15year	|	high	|	[Intang.assets-%]  high  15year	|
|	92	|	5year	|	high	|	[Intang.assets-%]  high  5year	|
|	92	|	7year	|	high	|	[Intang.assets-%]  high  7year	|
|	92	|	10year	|	high	|	[Intang.assets-%]  high  10year	|
|	92	|	3year	|	high	|	[Intang.assets-%]  high  3year	|
|	92	|	1year	|	high	|	[Intang.assets-%]  high  1year	|
|	92	|	last	|	latest	|	[Intang.assets-%]  latest 	|
|	92	|	15year	|	low	|	[Intang.assets-%]  low  15year	|
|	92	|	5year	|	low	|	[Intang.assets-%]  low  5year	|
|	92	|	7year	|	low	|	[Intang.assets-%]  low  7year	|
|	92	|	10year	|	low	|	[Intang.assets-%]  low  10year	|
|	92	|	3year	|	low	|	[Intang.assets-%]  low  3year	|
|	92	|	1year	|	low	|	[Intang.assets-%]  low  1year	|
|	92	|	15year	|	mean	|	[Intang.assets-%]  mean  15year	|
|	92	|	5year	|	mean	|	[Intang.assets-%]  mean  5year	|
|	92	|	7year	|	mean	|	[Intang.assets-%]  mean  7year	|
|	92	|	10year	|	mean	|	[Intang.assets-%]  mean  10year	|
|	92	|	3year	|	mean	|	[Intang.assets-%]  mean  3year	|
|	92	|	1year	|	mean	|	[Intang.assets-%]  mean  1year	|
|	92	|	15year	|	cagr	|	[Intang.assets-%]  cagr  15year	|
|	92	|	5year	|	cagr	|	[Intang.assets-%]  cagr  5year	|
|	92	|	7year	|	cagr	|	[Intang.assets-%]  cagr  7year	|
|	92	|	10year	|	cagr	|	[Intang.assets-%]  cagr  10year	|
|	92	|	3year	|	cagr	|	[Intang.assets-%]  cagr  3year	|
|	92	|	1year	|	cagr	|	[Intang.assets-%]  cagr  1year	|
|	93	|	15year	|	high	|	[Workingcapital-%]  high  15year	|
|	93	|	5year	|	high	|	[Workingcapital-%]  high  5year	|
|	93	|	7year	|	high	|	[Workingcapital-%]  high  7year	|
|	93	|	10year	|	high	|	[Workingcapital-%]  high  10year	|
|	93	|	3year	|	high	|	[Workingcapital-%]  high  3year	|
|	93	|	1year	|	high	|	[Workingcapital-%]  high  1year	|
|	93	|	last	|	latest	|	[Workingcapital-%]  latest	|
|	93	|	15year	|	low	|	[Workingcapital-%]  low  15year	|
|	93	|	5year	|	low	|	[Workingcapital-%]  low  5year	|
|	93	|	7year	|	low	|	[Workingcapital-%]  low  7year	|
|	93	|	10year	|	low	|	[Workingcapital-%]  low  10year	|
|	93	|	3year	|	low	|	[Workingcapital-%]  low  3year	|
|	93	|	1year	|	low	|	[Workingcapital-%]  low  1year	|
|	93	|	15year	|	mean	|	[Workingcapital-%]  mean  15year	|
|	93	|	5year	|	mean	|	[Workingcapital-%]  mean  5year	|
|	93	|	7year	|	mean	|	[Workingcapital-%]  mean  7year	|
|	93	|	10year	|	mean	|	[Workingcapital-%]  mean  10year	|
|	93	|	3year	|	mean	|	[Workingcapital-%]  mean  3year	|
|	93	|	1year	|	mean	|	[Workingcapital-%]  mean  1year	|
|	93	|	15year	|	cagr	|	[Workingcapital-%]  cagr  15year	|
|	93	|	5year	|	cagr	|	[Workingcapital-%]  cagr  5year	|
|	93	|	7year	|	cagr	|	[Workingcapital-%]  cagr  7year	|
|	93	|	10year	|	cagr	|	[Workingcapital-%]  cagr  10year	|
|	93	|	3year	|	cagr	|	[Workingcapital-%]  cagr  3year	|
|	93	|	1year	|	cagr	|	[Workingcapital-%]  cagr  1year	|
|	94	|	15year	|	high	|	[Revenue growth]  high  15year	|
|	94	|	5year	|	high	|	[Revenue growth]  high  5year	|
|	94	|	7year	|	high	|	[Revenue growth]  high  7year	|
|	94	|	10year	|	high	|	[Revenue growth]  high  10year	|
|	94	|	3year	|	high	|	[Revenue growth]  high  3year	|
|	94	|	1year	|	high	|	[Revenue growth]  high  1year	|
|	94	|	15year	|	low	|	[Revenue growth]  low  15year	|
|	94	|	5year	|	low	|	[Revenue growth]  low  5year	|
|	94	|	7year	|	low	|	[Revenue growth]  low  7year	|
|	94	|	10year	|	low	|	[Revenue growth]  low  10year	|
|	94	|	3year	|	low	|	[Revenue growth]  low  3year	|
|	94	|	1year	|	low	|	[Revenue growth]  low  1year	|
|	94	|	last	|	quarter	|	[Revenue growth]  quarter	|
|	94	|	15year	|	mean	|	[Revenue growth]  mean  15year	|
|	94	|	5year	|	mean	|	[Revenue growth]  mean  5year	|
|	94	|	7year	|	mean	|	[Revenue growth]  mean  7year	|
|	94	|	10year	|	mean	|	[Revenue growth]  mean  10year	|
|	94	|	3year	|	mean	|	[Revenue growth]  mean  3year	|
|	94	|	1year	|	mean	|	[Revenue growth]  mean  1year	|
|	94	|	15year	|	cagr	|	[Revenue growth]  cagr  15year	|
|	94	|	5year	|	cagr	|	[Revenue growth]  cagr  5year	|
|	94	|	7year	|	cagr	|	[Revenue growth]  cagr  7year	|
|	94	|	10year	|	cagr	|	[Revenue growth]  cagr  10year	|
|	94	|	3year	|	cagr	|	[Revenue growth]  cagr  3year	|
|	94	|	1year	|	cagr	|	[Revenue growth]  cagr  1year	|
|	97	|	15year	|	high	|	[Earnings growth]  high  15year	|
|	97	|	5year	|	high	|	[Earnings growth]  high  5year	|
|	97	|	7year	|	high	|	[Earnings growth]  high  7year	|
|	97	|	10year	|	high	|	[Earnings growth]  high  10year	|
|	97	|	3year	|	high	|	[Earnings growth]  high  3year	|
|	97	|	1year	|	high	|	[Earnings growth]  high  1year	|
|	97	|	15year	|	low	|	[Earnings growth]  low  15year	|
|	97	|	5year	|	low	|	[Earnings growth]  low  5year	|
|	97	|	7year	|	low	|	[Earnings growth]  low  7year	|
|	97	|	10year	|	low	|	[Earnings growth]  low  10year	|
|	97	|	3year	|	low	|	[Earnings growth]  low  3year	|
|	97	|	1year	|	low	|	[Earnings growth]  low  1year	|
|	97	|	last	|	quarter	|	[Earnings growth]  quarter	|
|	97	|	15year	|	mean	|	[Earnings growth]  mean  15year	|
|	97	|	5year	|	mean	|	[Earnings growth]  mean  5year	|
|	97	|	7year	|	mean	|	[Earnings growth]  mean  7year	|
|	97	|	10year	|	mean	|	[Earnings growth]  mean  10year	|
|	97	|	3year	|	mean	|	[Earnings growth]  mean  3year	|
|	97	|	1year	|	mean	|	[Earnings growth]  mean  1year	|
|	97	|	15year	|	cagr	|	[Earnings growth]  cagr  15year	|
|	97	|	5year	|	cagr	|	[Earnings growth]  cagr  5year	|
|	97	|	7year	|	cagr	|	[Earnings growth]  cagr  7year	|
|	97	|	10year	|	cagr	|	[Earnings growth]  cagr  10year	|
|	97	|	3year	|	cagr	|	[Earnings growth]  cagr  3year	|
|	97	|	1year	|	cagr	|	[Earnings growth]  cagr  1year	|
|	98	|	15year	|	high	|	[Dividend growth]  high  15year	|
|	98	|	5year	|	high	|	[Dividend growth]  high  5year	|
|	98	|	7year	|	high	|	[Dividend growth]  high  7year	|
|	98	|	10year	|	high	|	[Dividend growth]  high  10year	|
|	98	|	3year	|	high	|	[Dividend growth]  high  3year	|
|	98	|	1year	|	high	|	[Dividend growth]  high  1year	|
|	98	|	15year	|	low	|	[Dividend growth]  low  15year	|
|	98	|	5year	|	low	|	[Dividend growth]  low  5year	|
|	98	|	7year	|	low	|	[Dividend growth]  low  7year	|
|	98	|	10year	|	low	|	[Dividend growth]  low  10year	|
|	98	|	3year	|	low	|	[Dividend growth]  low  3year	|
|	98	|	1year	|	low	|	[Dividend growth]  low  1year	|
|	98	|	15year	|	cagr	|	[Dividend growth]  cagr  15year	|
|	98	|	5year	|	cagr	|	[Dividend growth]  cagr  5year	|
|	98	|	7year	|	cagr	|	[Dividend growth]  cagr  7year	|
|	98	|	10year	|	cagr	|	[Dividend growth]  cagr  10year	|
|	98	|	3year	|	cagr	|	[Dividend growth]  cagr  3year	|
|	98	|	1year	|	cagr	|	[Dividend growth]  cagr  1year	|
|	99	|	15year	|	high	|	[Book Value growth]  high  15year	|
|	99	|	5year	|	high	|	[Book Value growth]  high  5year	|
|	99	|	7year	|	high	|	[Book Value growth]  high  7year	|
|	99	|	10year	|	high	|	[Book Value growth]  high  10year	|
|	99	|	3year	|	high	|	[Book Value growth]  high  3year	|
|	99	|	1year	|	high	|	[Book Value growth]  high  1year	|
|	99	|	15year	|	low	|	[Book Value growth]  low  15year	|
|	99	|	5year	|	low	|	[Book Value growth]  low  5year	|
|	99	|	7year	|	low	|	[Book Value growth]  low  7year	|
|	99	|	10year	|	low	|	[Book Value growth]  low  10year	|
|	99	|	3year	|	low	|	[Book Value growth]  low  3year	|
|	99	|	1year	|	low	|	[Book Value growth]  low  1year	|
|	99	|	last	|	quarter	|	[Book Value growth]  quarter	|
|	99	|	15year	|	mean	|	[Book Value growth]  mean  15year	|
|	99	|	5year	|	mean	|	[Book Value growth]  mean  5year	|
|	99	|	7year	|	mean	|	[Book Value growth]  mean  7year	|
|	99	|	10year	|	mean	|	[Book Value growth]  mean  10year	|
|	99	|	3year	|	mean	|	[Book Value growth]  mean  3year	|
|	99	|	1year	|	mean	|	[Book Value growth]  mean  1year	|
|	99	|	15year	|	cagr	|	[Book Value growth]  cagr  15year	|
|	99	|	5year	|	cagr	|	[Book Value growth]  cagr  5year	|
|	99	|	7year	|	cagr	|	[Book Value growth]  cagr  7year	|
|	99	|	10year	|	cagr	|	[Book Value growth]  cagr  10year	|
|	99	|	3year	|	cagr	|	[Book Value growth]  cagr  3year	|
|	99	|	1year	|	cagr	|	[Book Value growth]  cagr  1year	|

