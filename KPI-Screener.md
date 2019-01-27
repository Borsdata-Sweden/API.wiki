# Overview
One Kpi returned as a list for all Instruments.  
The KPI always return the lastest value based on last report and EndDay price.  


# Sample
You like to get a list of latest P/E for all companies.  

http://bdapidev.azurewebsites.net/api/v1/instruments/kpis/2/15year/mean?authKey=[your Api Key]
> Wrong URL

# Return data
You will get a datalist of values. 

| Value | Desc | 
| :---         |     :---    |  
| i   | Instrument= BorsdataId   | 
| n     | Number       | 
| s | string       | 

Some Kpis return numbers and some Kpis return strings.  
There is Kpis that give both.  
Its up to you to select the correct value based on what Kpi you asking for.  

The i (instrument) needs to be mapped to the list 

# Screener API Browser
In the screener at Borsdata you will see an "API URL" button inside the Kpi selection window.  
https://borsdata.se/en/screener  
The Url will show you the uniqe Api call for the selected KPI.  


# Kpi Screener List

|	KpiId	|	Calc	|	Time	|	Description	|
|       ---     |     ----          |     ----          |        ----               |
|	1	|	high	|	15year	|	[Dividend Yield]  high  15year	|
|	1	|	high	|	5year	|	[Dividend Yield]  high  5year	|
|	1	|	high	|	7year	|	[Dividend Yield]  high  7year	|
|	1	|	high	|	10year	|	[Dividend Yield]  high  10year	|
|	1	|	high	|	3year	|	[Dividend Yield]  high  3year	|
|	1	|	high	|	1year	|	[Dividend Yield]  high  1year	|
|	1	|	latest	|	last	|	[Dividend Yield]  latest	|
|	1	|	low	|	15year	|	[Dividend Yield]  low  15year	|
|	1	|	low	|	5year	|	[Dividend Yield]  low  5year	|
|	1	|	low	|	7year	|	[Dividend Yield]  low  7year	|
|	1	|	low	|	10year	|	[Dividend Yield]  low  10year	|
|	1	|	low	|	3year	|	[Dividend Yield]  low  3year	|
|	1	|	low	|	1year	|	[Dividend Yield]  low  1year	|
|	1	|	mean	|	15year	|	[Dividend Yield]  mean  15year	|
|	1	|	mean	|	5year	|	[Dividend Yield]  mean  5year	|
|	1	|	mean	|	7year	|	[Dividend Yield]  mean  7year	|
|	1	|	mean	|	10year	|	[Dividend Yield]  mean  10year	|
|	1	|	mean	|	3year	|	[Dividend Yield]  mean  3year	|
|	1	|	mean	|	1year	|	[Dividend Yield]  mean  1year	|
|	1	|	sum	|	15year	|	[Dividend Yield]  sum  15year	|
|	1	|	sum	|	5year	|	[Dividend Yield]  sum  5year	|
|	1	|	sum	|	7year	|	[Dividend Yield]  sum  7year	|
|	1	|	sum	|	10year	|	[Dividend Yield]  sum  10year	|
|	1	|	sum	|	3year	|	[Dividend Yield]  sum  3year	|
|	1	|	sum	|	1year	|	[Dividend Yield]  sum  1year	|
|	1	|	cagr	|	15year	|	[Dividend Yield]  cagr  15year	|
|	1	|	cagr	|	5year	|	[Dividend Yield]  cagr  5year	|
|	1	|	cagr	|	7year	|	[Dividend Yield]  cagr  7year	|
|	1	|	cagr	|	10year	|	[Dividend Yield]  cagr  10year	|
|	1	|	cagr	|	3year	|	[Dividend Yield]  cagr  3year	|
|	1	|	cagr	|	1year	|	[Dividend Yield]  cagr  1year	|
|	10	|	high	|	15year	|	[EV/EBIT]  high  15year	|
|	10	|	high	|	5year	|	[EV/EBIT]  high  5year	|
|	10	|	high	|	7year	|	[EV/EBIT]  high  7year	|
|	10	|	high	|	10year	|	[EV/EBIT]  high  10year	|
|	10	|	high	|	3year	|	[EV/EBIT]  high  3year	|
|	10	|	high	|	1year	|	[EV/EBIT]  high  1year	|
|	10	|	latest	|	last	|	[EV/EBIT]  latest	|
|	10	|	low	|	15year	|	[EV/EBIT]  low  15year	|
|	10	|	low	|	5year	|	[EV/EBIT]  low  5year	|
|	10	|	low	|	7year	|	[EV/EBIT]  low  7year	|
|	10	|	low	|	10year	|	[EV/EBIT]  low  10year	|
|	10	|	low	|	3year	|	[EV/EBIT]  low  3year	|
|	10	|	low	|	1year	|	[EV/EBIT]  low  1year	|
|	10	|	mean	|	15year	|	[EV/EBIT]  mean  15year	|
|	10	|	mean	|	5year	|	[EV/EBIT]  mean  5year	|
|	10	|	mean	|	7year	|	[EV/EBIT]  mean  7year	|
|	10	|	mean	|	10year	|	[EV/EBIT]  mean  10year	|
|	10	|	mean	|	3year	|	[EV/EBIT]  mean  3year	|
|	10	|	mean	|	1year	|	[EV/EBIT]  mean  1year	|
|	10	|	cagr	|	15year	|	[EV/EBIT]  cagr  15year	|
|	10	|	cagr	|	5year	|	[EV/EBIT]  cagr  5year	|
|	10	|	cagr	|	7year	|	[EV/EBIT]  cagr  7year	|
|	10	|	cagr	|	10year	|	[EV/EBIT]  cagr  10year	|
|	10	|	cagr	|	3year	|	[EV/EBIT]  cagr  3year	|
|	10	|	cagr	|	1year	|	[EV/EBIT]  cagr  1year	|
|	100	|	high	|	15year	|	[Assets growth]  high  15year	|
|	100	|	high	|	5year	|	[Assets growth]  high  5year	|
|	100	|	high	|	7year	|	[Assets growth]  high  7year	|
|	100	|	high	|	10year	|	[Assets growth]  high  10year	|
|	100	|	high	|	3year	|	[Assets growth]  high  3year	|
|	100	|	high	|	1year	|	[Assets growth]  high  1year	|
|	100	|	low	|	15year	|	[Assets growth]  low  15year	|
|	100	|	low	|	5year	|	[Assets growth]  low  5year	|
|	100	|	low	|	7year	|	[Assets growth]  low  7year	|
|	100	|	low	|	10year	|	[Assets growth]  low  10year	|
|	100	|	low	|	3year	|	[Assets growth]  low  3year	|
|	100	|	low	|	1year	|	[Assets growth]  low  1year	|
|	100	|	latest	|	last	|	[Assets growth]  latest	|
|	100	|	mean	|	15year	|	[Assets growth]  mean  15year	|
|	100	|	mean	|	5year	|	[Assets growth]  mean  5year	|
|	100	|	mean	|	7year	|	[Assets growth]  mean  7year	|
|	100	|	mean	|	10year	|	[Assets growth]  mean  10year	|
|	100	|	mean	|	3year	|	[Assets growth]  mean  3year	|
|	100	|	mean	|	1year	|	[Assets growth]  mean  1year	|
|	100	|	cagr	|	15year	|	[Assets growth]  cagr  15year	|
|	100	|	cagr	|	5year	|	[Assets growth]  cagr  5year	|
|	100	|	cagr	|	7year	|	[Assets growth]  cagr  7year	|
|	100	|	cagr	|	10year	|	[Assets growth]  cagr  10year	|
|	100	|	cagr	|	3year	|	[Assets growth]  cagr  3year	|
|	100	|	cagr	|	1year	|	[Assets growth]  cagr  1year	|
|	11	|	high	|	15year	|	[EV/EBITDA]  high  15year	|
|	11	|	high	|	5year	|	[EV/EBITDA]  high  5year	|
|	11	|	high	|	7year	|	[EV/EBITDA]  high  7year	|
|	11	|	high	|	10year	|	[EV/EBITDA]  high  10year	|
|	11	|	high	|	3year	|	[EV/EBITDA]  high  3year	|
|	11	|	high	|	1year	|	[EV/EBITDA]  high  1year	|
|	11	|	latest	|	last	|	[EV/EBITDA]  latest	|
|	11	|	low	|	15year	|	[EV/EBITDA]  low  15year	|
|	11	|	low	|	5year	|	[EV/EBITDA]  low  5year	|
|	11	|	low	|	7year	|	[EV/EBITDA]  low  7year	|
|	11	|	low	|	10year	|	[EV/EBITDA]  low  10year	|
|	11	|	low	|	3year	|	[EV/EBITDA]  low  3year	|
|	11	|	low	|	1year	|	[EV/EBITDA]  low  1year	|
|	11	|	mean	|	15year	|	[EV/EBITDA]  mean  15year	|
|	11	|	mean	|	5year	|	[EV/EBITDA]  mean  5year	|
|	11	|	mean	|	7year	|	[EV/EBITDA]  mean  7year	|
|	11	|	mean	|	10year	|	[EV/EBITDA]  mean  10year	|
|	11	|	mean	|	3year	|	[EV/EBITDA]  mean  3year	|
|	11	|	mean	|	1year	|	[EV/EBITDA]  mean  1year	|
|	11	|	cagr	|	15year	|	[EV/EBITDA]  cagr  15year	|
|	11	|	cagr	|	5year	|	[EV/EBITDA]  cagr  5year	|
|	11	|	cagr	|	7year	|	[EV/EBITDA]  cagr  7year	|
|	11	|	cagr	|	10year	|	[EV/EBITDA]  cagr  10year	|
|	11	|	cagr	|	3year	|	[EV/EBITDA]  cagr  3year	|
|	11	|	cagr	|	1year	|	[EV/EBITDA]  cagr  1year	|
|	12	|	high	|	15year	|	[EV/E]  high  15year	|
|	12	|	high	|	5year	|	[EV/E]  high  5year	|
|	12	|	high	|	7year	|	[EV/E]  high  7year	|
|	12	|	high	|	10year	|	[EV/E]  high  10year	|
|	12	|	high	|	3year	|	[EV/E]  high  3year	|
|	12	|	high	|	1year	|	[EV/E]  high  1year	|
|	12	|	latest	|	last	|	[EV/E]  latest	|
|	12	|	low	|	15year	|	[EV/E]  low  15year	|
|	12	|	low	|	5year	|	[EV/E]  low  5year	|
|	12	|	low	|	7year	|	[EV/E]  low  7year	|
|	12	|	low	|	10year	|	[EV/E]  low  10year	|
|	12	|	low	|	3year	|	[EV/E]  low  3year	|
|	12	|	low	|	1year	|	[EV/E]  low  1year	|
|	12	|	mean	|	15year	|	[EV/E]  mean  15year	|
|	12	|	mean	|	5year	|	[EV/E]  mean  5year	|
|	12	|	mean	|	7year	|	[EV/E]  mean  7year	|
|	12	|	mean	|	10year	|	[EV/E]  mean  10year	|
|	12	|	mean	|	3year	|	[EV/E]  mean  3year	|
|	12	|	mean	|	1year	|	[EV/E]  mean  1year	|
|	12	|	cagr	|	15year	|	[EV/E]  cagr  15year	|
|	12	|	cagr	|	5year	|	[EV/E]  cagr  5year	|
|	12	|	cagr	|	7year	|	[EV/E]  cagr  7year	|
|	12	|	cagr	|	10year	|	[EV/E]  cagr  10year	|
|	12	|	cagr	|	3year	|	[EV/E]  cagr  3year	|
|	12	|	cagr	|	1year	|	[EV/E]  cagr  1year	|
|	125	|	high	|	15year	|	[Profit  before tax]  high  15year	|
|	125	|	high	|	5year	|	[Profit  before tax]  high  5year	|
|	125	|	high	|	7year	|	[Profit  before tax]  high  7year	|
|	125	|	high	|	10year	|	[Profit  before tax]  high  10year	|
|	125	|	high	|	3year	|	[Profit  before tax]  high  3year	|
|	125	|	high	|	1year	|	[Profit  before tax]  high  1year	|
|	125	|	low	|	15year	|	[Profit  before tax]  low  15year	|
|	125	|	low	|	5year	|	[Profit  before tax]  low  5year	|
|	125	|	low	|	7year	|	[Profit  before tax]  low  7year	|
|	125	|	low	|	10year	|	[Profit  before tax]  low  10year	|
|	125	|	low	|	3year	|	[Profit  before tax]  low  3year	|
|	125	|	low	|	1year	|	[Profit  before tax]  low  1year	|
|	125	|	latest	|	last	|	[Profit  before tax] latest	|
|	125	|	mean	|	15year	|	[Profit  before tax]  mean  15year	|
|	125	|	mean	|	5year	|	[Profit  before tax]  mean  5year	|
|	125	|	mean	|	7year	|	[Profit  before tax]  mean  7year	|
|	125	|	mean	|	10year	|	[Profit  before tax]  mean  10year	|
|	125	|	mean	|	3year	|	[Profit  before tax]  mean  3year	|
|	125	|	mean	|	1year	|	[Profit  before tax]  mean  1year	|
|	125	|	sum	|	15year	|	[Profit  before tax]  sum  15year	|
|	125	|	sum	|	5year	|	[Profit  before tax]  sum  5year	|
|	125	|	sum	|	7year	|	[Profit  before tax]  sum  7year	|
|	125	|	sum	|	10year	|	[Profit  before tax]  sum  10year	|
|	125	|	sum	|	3year	|	[Profit  before tax]  sum  3year	|
|	125	|	sum	|	1year	|	[Profit  before tax]  sum  1year	|
|	125	|	cagr	|	15year	|	[Profit  before tax]  cagr  15year	|
|	125	|	cagr	|	5year	|	[Profit  before tax]  cagr  5year	|
|	125	|	cagr	|	7year	|	[Profit  before tax]  cagr  7year	|
|	125	|	cagr	|	10year	|	[Profit  before tax]  cagr  10year	|
|	125	|	cagr	|	3year	|	[Profit  before tax]  cagr  3year	|
|	125	|	cagr	|	1year	|	[Profit  before tax]  cagr  1year	|
|	125	|	psh	|	last	|	[Profit  before tax]  psh	|
|	126	|	high	|	15year	|	[Intangible assets]  high  15year	|
|	126	|	high	|	5year	|	[Intangible assets]  high  5year	|
|	126	|	high	|	7year	|	[Intangible assets]  high  7year	|
|	126	|	high	|	10year	|	[Intangible assets]  high  10year	|
|	126	|	high	|	3year	|	[Intangible assets]  high  3year	|
|	126	|	high	|	1year	|	[Intangible assets]  high  1year	|
|	126	|	low	|	15year	|	[Intangible assets]  low  15year	|
|	126	|	low	|	5year	|	[Intangible assets]  low  5year	|
|	126	|	low	|	7year	|	[Intangible assets]  low  7year	|
|	126	|	low	|	10year	|	[Intangible assets]  low  10year	|
|	126	|	low	|	3year	|	[Intangible assets]  low  3year	|
|	126	|	low	|	1year	|	[Intangible assets]  low  1year	|
|	126	|	latest	|	last	|	[Intangible assets] latest	|
|	126	|	mean	|	15year	|	[Intangible assets]  mean  15year	|
|	126	|	mean	|	5year	|	[Intangible assets]  mean  5year	|
|	126	|	mean	|	7year	|	[Intangible assets]  mean  7year	|
|	126	|	mean	|	10year	|	[Intangible assets]  mean  10year	|
|	126	|	mean	|	3year	|	[Intangible assets]  mean  3year	|
|	126	|	mean	|	1year	|	[Intangible assets]  mean  1year	|
|	126	|	sum	|	15year	|	[Intangible assets]  sum  15year	|
|	126	|	sum	|	5year	|	[Intangible assets]  sum  5year	|
|	126	|	sum	|	7year	|	[Intangible assets]  sum  7year	|
|	126	|	sum	|	10year	|	[Intangible assets]  sum  10year	|
|	126	|	sum	|	3year	|	[Intangible assets]  sum  3year	|
|	126	|	sum	|	1year	|	[Intangible assets]  sum  1year	|
|	126	|	cagr	|	15year	|	[Intangible assets]  cagr  15year	|
|	126	|	cagr	|	5year	|	[Intangible assets]  cagr  5year	|
|	126	|	cagr	|	7year	|	[Intangible assets]  cagr  7year	|
|	126	|	cagr	|	10year	|	[Intangible assets]  cagr  10year	|
|	126	|	cagr	|	3year	|	[Intangible assets]  cagr  3year	|
|	126	|	cagr	|	1year	|	[Intangible assets]  cagr  1year	|
|	126	|	psh	|	last	|	[Intangible assets]  psh	|
|	127	|	high	|	15year	|	[Tangible assets]  high  15year	|
|	127	|	high	|	5year	|	[Tangible assets]  high  5year	|
|	127	|	high	|	7year	|	[Tangible assets]  high  7year	|
|	127	|	high	|	10year	|	[Tangible assets]  high  10year	|
|	127	|	high	|	3year	|	[Tangible assets]  high  3year	|
|	127	|	high	|	1year	|	[Tangible assets]  high  1year	|
|	127	|	low	|	15year	|	[Tangible assets]  low  15year	|
|	127	|	low	|	5year	|	[Tangible assets]  low  5year	|
|	127	|	low	|	7year	|	[Tangible assets]  low  7year	|
|	127	|	low	|	10year	|	[Tangible assets]  low  10year	|
|	127	|	low	|	3year	|	[Tangible assets]  low  3year	|
|	127	|	low	|	1year	|	[Tangible assets]  low  1year	|
|	127	|	latest	|	last	|	[Tangible assets]  latest	|
|	127	|	mean	|	15year	|	[Tangible assets]  mean  15year	|
|	127	|	mean	|	5year	|	[Tangible assets]  mean  5year	|
|	127	|	mean	|	7year	|	[Tangible assets]  mean  7year	|
|	127	|	mean	|	10year	|	[Tangible assets]  mean  10year	|
|	127	|	mean	|	3year	|	[Tangible assets]  mean  3year	|
|	127	|	mean	|	1year	|	[Tangible assets]  mean  1year	|
|	127	|	sum	|	15year	|	[Tangible assets]  sum  15year	|
|	127	|	sum	|	5year	|	[Tangible assets]  sum  5year	|
|	127	|	sum	|	7year	|	[Tangible assets]  sum  7year	|
|	127	|	sum	|	10year	|	[Tangible assets]  sum  10year	|
|	127	|	sum	|	3year	|	[Tangible assets]  sum  3year	|
|	127	|	sum	|	1year	|	[Tangible assets]  sum  1year	|
|	127	|	cagr	|	15year	|	[Tangible assets]  cagr  15year	|
|	127	|	cagr	|	5year	|	[Tangible assets]  cagr  5year	|
|	127	|	cagr	|	7year	|	[Tangible assets]  cagr  7year	|
|	127	|	cagr	|	10year	|	[Tangible assets]  cagr  10year	|
|	127	|	cagr	|	3year	|	[Tangible assets]  cagr  3year	|
|	127	|	cagr	|	1year	|	[Tangible assets]  cagr  1year	|
|	127	|	psh	|	last	|	[Tangible assets]  psh	|
|	129	|	high	|	15year	|	[Non-current assets]  high  15year	|
|	129	|	high	|	5year	|	[Non-current assets]  high  5year	|
|	129	|	high	|	7year	|	[Non-current assets]  high  7year	|
|	129	|	high	|	10year	|	[Non-current assets]  high  10year	|
|	129	|	high	|	3year	|	[Non-current assets]  high  3year	|
|	129	|	high	|	1year	|	[Non-current assets]  high  1year	|
|	129	|	low	|	15year	|	[Non-current assets]  low  15year	|
|	129	|	low	|	5year	|	[Non-current assets]  low  5year	|
|	129	|	low	|	7year	|	[Non-current assets]  low  7year	|
|	129	|	low	|	10year	|	[Non-current assets]  low  10year	|
|	129	|	low	|	3year	|	[Non-current assets]  low  3year	|
|	129	|	low	|	1year	|	[Non-current assets]  low  1year	|
|	129	|	latest	|	last	|	[Non-current assets]  latest	|
|	129	|	mean	|	15year	|	[Non-current assets]  mean  15year	|
|	129	|	mean	|	5year	|	[Non-current assets]  mean  5year	|
|	129	|	mean	|	7year	|	[Non-current assets]  mean  7year	|
|	129	|	mean	|	10year	|	[Non-current assets]  mean  10year	|
|	129	|	mean	|	3year	|	[Non-current assets]  mean  3year	|
|	129	|	mean	|	1year	|	[Non-current assets]  mean  1year	|
|	129	|	sum	|	15year	|	[Non-current assets]  sum  15year	|
|	129	|	sum	|	5year	|	[Non-current assets]  sum  5year	|
|	129	|	sum	|	7year	|	[Non-current assets]  sum  7year	|
|	129	|	sum	|	10year	|	[Non-current assets]  sum  10year	|
|	129	|	sum	|	3year	|	[Non-current assets]  sum  3year	|
|	129	|	sum	|	1year	|	[Non-current assets]  sum  1year	|
|	129	|	cagr	|	15year	|	[Non-current assets]  cagr  15year	|
|	129	|	cagr	|	5year	|	[Non-current assets]  cagr  5year	|
|	129	|	cagr	|	7year	|	[Non-current assets]  cagr  7year	|
|	129	|	cagr	|	10year	|	[Non-current assets]  cagr  10year	|
|	129	|	cagr	|	3year	|	[Non-current assets]  cagr  3year	|
|	129	|	cagr	|	1year	|	[Non-current assets]  cagr  1year	|
|	129	|	psh	|	last	|	[Non-current assets]  psh	|
|	13	|	high	|	15year	|	[EV/FCF]  high  15year	|
|	13	|	high	|	5year	|	[EV/FCF]  high  5year	|
|	13	|	high	|	7year	|	[EV/FCF]  high  7year	|
|	13	|	high	|	10year	|	[EV/FCF]  high  10year	|
|	13	|	high	|	3year	|	[EV/FCF]  high  3year	|
|	13	|	high	|	1year	|	[EV/FCF]  high  1year	|
|	13	|	latest	|	last	|	[EV/FCF]  latest	|
|	13	|	low	|	15year	|	[EV/FCF]  low  15year	|
|	13	|	low	|	5year	|	[EV/FCF]  low  5year	|
|	13	|	low	|	7year	|	[EV/FCF]  low  7year	|
|	13	|	low	|	10year	|	[EV/FCF]  low  10year	|
|	13	|	low	|	3year	|	[EV/FCF]  low  3year	|
|	13	|	low	|	1year	|	[EV/FCF]  low  1year	|
|	13	|	mean	|	15year	|	[EV/FCF]  mean  15year	|
|	13	|	mean	|	5year	|	[EV/FCF]  mean  5year	|
|	13	|	mean	|	7year	|	[EV/FCF]  mean  7year	|
|	13	|	mean	|	10year	|	[EV/FCF]  mean  10year	|
|	13	|	mean	|	3year	|	[EV/FCF]  mean  3year	|
|	13	|	mean	|	1year	|	[EV/FCF]  mean  1year	|
|	13	|	cagr	|	15year	|	[EV/FCF]  cagr  15year	|
|	13	|	cagr	|	5year	|	[EV/FCF]  cagr  5year	|
|	13	|	cagr	|	7year	|	[EV/FCF]  cagr  7year	|
|	13	|	cagr	|	10year	|	[EV/FCF]  cagr  10year	|
|	13	|	cagr	|	3year	|	[EV/FCF]  cagr  3year	|
|	13	|	cagr	|	1year	|	[EV/FCF]  cagr  1year	|
|	130	|	high	|	15year	|	[Cash]  high  15year	|
|	130	|	high	|	5year	|	[Cash]  high  5year	|
|	130	|	high	|	7year	|	[Cash]  high  7year	|
|	130	|	high	|	10year	|	[Cash]  high  10year	|
|	130	|	high	|	3year	|	[Cash]  high  3year	|
|	130	|	high	|	1year	|	[Cash]  high  1year	|
|	130	|	low	|	15year	|	[Cash]  low  15year	|
|	130	|	low	|	5year	|	[Cash]  low  5year	|
|	130	|	low	|	7year	|	[Cash]  low  7year	|
|	130	|	low	|	10year	|	[Cash]  low  10year	|
|	130	|	low	|	3year	|	[Cash]  low  3year	|
|	130	|	low	|	1year	|	[Cash]  low  1year	|
|	130	|	latest	|	last	|	[Cash]  latest	|
|	130	|	mean	|	15year	|	[Cash]  mean  15year	|
|	130	|	mean	|	5year	|	[Cash]  mean  5year	|
|	130	|	mean	|	7year	|	[Cash]  mean  7year	|
|	130	|	mean	|	10year	|	[Cash]  mean  10year	|
|	130	|	mean	|	3year	|	[Cash]  mean  3year	|
|	130	|	mean	|	1year	|	[Cash]  mean  1year	|
|	130	|	sum	|	15year	|	[Cash]  sum  15year	|
|	130	|	sum	|	5year	|	[Cash]  sum  5year	|
|	130	|	sum	|	7year	|	[Cash]  sum  7year	|
|	130	|	sum	|	10year	|	[Cash]  sum  10year	|
|	130	|	sum	|	3year	|	[Cash]  sum  3year	|
|	130	|	sum	|	1year	|	[Cash]  sum  1year	|
|	130	|	cagr	|	15year	|	[Cash]  cagr  15year	|
|	130	|	cagr	|	5year	|	[Cash]  cagr  5year	|
|	130	|	cagr	|	7year	|	[Cash]  cagr  7year	|
|	130	|	cagr	|	10year	|	[Cash]  cagr  10year	|
|	130	|	cagr	|	3year	|	[Cash]  cagr  3year	|
|	130	|	cagr	|	1year	|	[Cash]  cagr  1year	|
|	130	|	psh	|	last	|	[Cash]  psh	|
|	131	|	high	|	15year	|	[Current assets]  high  15year	|
|	131	|	high	|	5year	|	[Current assets]  high  5year	|
|	131	|	high	|	7year	|	[Current assets]  high  7year	|
|	131	|	high	|	10year	|	[Current assets]  high  10year	|
|	131	|	high	|	3year	|	[Current assets]  high  3year	|
|	131	|	high	|	1year	|	[Current assets]  high  1year	|
|	131	|	low	|	15year	|	[Current assets]  low  15year	|
|	131	|	low	|	5year	|	[Current assets]  low  5year	|
|	131	|	low	|	7year	|	[Current assets]  low  7year	|
|	131	|	low	|	10year	|	[Current assets]  low  10year	|
|	131	|	low	|	3year	|	[Current assets]  low  3year	|
|	131	|	low	|	1year	|	[Current assets]  low  1year	|
|	131	|	latest	|	last	|	[Current assets]  latest	|
|	131	|	mean	|	15year	|	[Current assets]  mean  15year	|
|	131	|	mean	|	5year	|	[Current assets]  mean  5year	|
|	131	|	mean	|	7year	|	[Current assets]  mean  7year	|
|	131	|	mean	|	10year	|	[Current assets]  mean  10year	|
|	131	|	mean	|	3year	|	[Current assets]  mean  3year	|
|	131	|	mean	|	1year	|	[Current assets]  mean  1year	|
|	131	|	sum	|	15year	|	[Current assets]  sum  15year	|
|	131	|	sum	|	5year	|	[Current assets]  sum  5year	|
|	131	|	sum	|	7year	|	[Current assets]  sum  7year	|
|	131	|	sum	|	10year	|	[Current assets]  sum  10year	|
|	131	|	sum	|	3year	|	[Current assets]  sum  3year	|
|	131	|	sum	|	1year	|	[Current assets]  sum  1year	|
|	131	|	cagr	|	15year	|	[Current assets]  cagr  15year	|
|	131	|	cagr	|	5year	|	[Current assets]  cagr  5year	|
|	131	|	cagr	|	7year	|	[Current assets]  cagr  7year	|
|	131	|	cagr	|	10year	|	[Current assets]  cagr  10year	|
|	131	|	cagr	|	3year	|	[Current assets]  cagr  3year	|
|	131	|	cagr	|	1year	|	[Current assets]  cagr  1year	|
|	131	|	psh	|	last	|	[Current assets]  psh	|
|	132	|	high	|	15year	|	[Non-current liabilities]  high  15year	|
|	132	|	high	|	5year	|	[Non-current liabilities]  high  5year	|
|	132	|	high	|	7year	|	[Non-current liabilities]  high  7year	|
|	132	|	high	|	10year	|	[Non-current liabilities]  high  10year	|
|	132	|	high	|	3year	|	[Non-current liabilities]  high  3year	|
|	132	|	high	|	1year	|	[Non-current liabilities]  high  1year	|
|	132	|	low	|	15year	|	[Non-current liabilities]  low  15year	|
|	132	|	low	|	5year	|	[Non-current liabilities]  low  5year	|
|	132	|	low	|	7year	|	[Non-current liabilities]  low  7year	|
|	132	|	low	|	10year	|	[Non-current liabilities]  low  10year	|
|	132	|	low	|	3year	|	[Non-current liabilities]  low  3year	|
|	132	|	low	|	1year	|	[Non-current liabilities]  low  1year	|
|	132	|	latest	|	last	|	[Non-current liabilities]  latest	|
|	132	|	mean	|	15year	|	[Non-current liabilities]  mean  15year	|
|	132	|	mean	|	5year	|	[Non-current liabilities]  mean  5year	|
|	132	|	mean	|	7year	|	[Non-current liabilities]  mean  7year	|
|	132	|	mean	|	10year	|	[Non-current liabilities]  mean  10year	|
|	132	|	mean	|	3year	|	[Non-current liabilities]  mean  3year	|
|	132	|	mean	|	1year	|	[Non-current liabilities]  mean  1year	|
|	132	|	sum	|	15year	|	[Non-current liabilities]  sum  15year	|
|	132	|	sum	|	5year	|	[Non-current liabilities]  sum  5year	|
|	132	|	sum	|	7year	|	[Non-current liabilities]  sum  7year	|
|	132	|	sum	|	10year	|	[Non-current liabilities]  sum  10year	|
|	132	|	sum	|	3year	|	[Non-current liabilities]  sum  3year	|
|	132	|	sum	|	1year	|	[Non-current liabilities]  sum  1year	|
|	132	|	cagr	|	15year	|	[Non-current liabilities]  cagr  15year	|
|	132	|	cagr	|	5year	|	[Non-current liabilities]  cagr  5year	|
|	132	|	cagr	|	7year	|	[Non-current liabilities]  cagr  7year	|
|	132	|	cagr	|	10year	|	[Non-current liabilities]  cagr  10year	|
|	132	|	cagr	|	3year	|	[Non-current liabilities]  cagr  3year	|
|	132	|	cagr	|	1year	|	[Non-current liabilities]  cagr  1year	|
|	132	|	psh	|	last	|	[Non-current liabilities]  psh	|
|	133	|	high	|	15year	|	[Current liabilities]  high  15year	|
|	133	|	high	|	5year	|	[Current liabilities]  high  5year	|
|	133	|	high	|	7year	|	[Current liabilities]  high  7year	|
|	133	|	high	|	10year	|	[Current liabilities]  high  10year	|
|	133	|	high	|	3year	|	[Current liabilities]  high  3year	|
|	133	|	high	|	1year	|	[Current liabilities]  high  1year	|
|	133	|	low	|	15year	|	[Current liabilities]  low  15year	|
|	133	|	low	|	5year	|	[Current liabilities]  low  5year	|
|	133	|	low	|	7year	|	[Current liabilities]  low  7year	|
|	133	|	low	|	10year	|	[Current liabilities]  low  10year	|
|	133	|	low	|	3year	|	[Current liabilities]  low  3year	|
|	133	|	low	|	1year	|	[Current liabilities]  low  1year	|
|	133	|	latest	|	last	|	[Current liabilities]  latest	|
|	133	|	mean	|	15year	|	[Current liabilities]  mean  15year	|
|	133	|	mean	|	5year	|	[Current liabilities]  mean  5year	|
|	133	|	mean	|	7year	|	[Current liabilities]  mean  7year	|
|	133	|	mean	|	10year	|	[Current liabilities]  mean  10year	|
|	133	|	mean	|	3year	|	[Current liabilities]  mean  3year	|
|	133	|	mean	|	1year	|	[Current liabilities]  mean  1year	|
|	133	|	sum	|	15year	|	[Current liabilities]  sum  15year	|
|	133	|	sum	|	5year	|	[Current liabilities]  sum  5year	|
|	133	|	sum	|	7year	|	[Current liabilities]  sum  7year	|
|	133	|	sum	|	10year	|	[Current liabilities]  sum  10year	|
|	133	|	sum	|	3year	|	[Current liabilities]  sum  3year	|
|	133	|	sum	|	1year	|	[Current liabilities]  sum  1year	|
|	133	|	cagr	|	15year	|	[Current liabilities]  cagr  15year	|
|	133	|	cagr	|	5year	|	[Current liabilities]  cagr  5year	|
|	133	|	cagr	|	7year	|	[Current liabilities]  cagr  7year	|
|	133	|	cagr	|	10year	|	[Current liabilities]  cagr  10year	|
|	133	|	cagr	|	3year	|	[Current liabilities]  cagr  3year	|
|	133	|	cagr	|	1year	|	[Current liabilities]  cagr  1year	|
|	133	|	psh	|	last	|	[Current liabilities]  psh	|
|	134	|	high	|	15year	|	[Total Equity and Liabilities]  high  15year	|
|	134	|	high	|	5year	|	[Total Equity and Liabilities]  high  5year	|
|	134	|	high	|	7year	|	[Total Equity and Liabilities]  high  7year	|
|	134	|	high	|	10year	|	[Total Equity and Liabilities]  high  10year	|
|	134	|	high	|	3year	|	[Total Equity and Liabilities]  high  3year	|
|	134	|	high	|	1year	|	[Total Equity and Liabilities]  high  1year	|
|	134	|	low	|	15year	|	[Total Equity and Liabilities]  low  15year	|
|	134	|	low	|	5year	|	[Total Equity and Liabilities]  low  5year	|
|	134	|	low	|	7year	|	[Total Equity and Liabilities]  low  7year	|
|	134	|	low	|	10year	|	[Total Equity and Liabilities]  low  10year	|
|	134	|	low	|	3year	|	[Total Equity and Liabilities]  low  3year	|
|	134	|	low	|	1year	|	[Total Equity and Liabilities]  low  1year	|
|	134	|	latest	|	last	|	[Total Equity and Liabilities]  latest	|
|	134	|	mean	|	15year	|	[Total Equity and Liabilities]  mean  15year	|
|	134	|	mean	|	5year	|	[Total Equity and Liabilities]  mean  5year	|
|	134	|	mean	|	7year	|	[Total Equity and Liabilities]  mean  7year	|
|	134	|	mean	|	10year	|	[Total Equity and Liabilities]  mean  10year	|
|	134	|	mean	|	3year	|	[Total Equity and Liabilities]  mean  3year	|
|	134	|	mean	|	1year	|	[Total Equity and Liabilities]  mean  1year	|
|	134	|	sum	|	15year	|	[Total Equity and Liabilities]  sum  15year	|
|	134	|	sum	|	5year	|	[Total Equity and Liabilities]  sum  5year	|
|	134	|	sum	|	7year	|	[Total Equity and Liabilities]  sum  7year	|
|	134	|	sum	|	10year	|	[Total Equity and Liabilities]  sum  10year	|
|	134	|	sum	|	3year	|	[Total Equity and Liabilities]  sum  3year	|
|	134	|	sum	|	1year	|	[Total Equity and Liabilities]  sum  1year	|
|	134	|	cagr	|	15year	|	[Total Equity and Liabilities]  cagr  15year	|
|	134	|	cagr	|	5year	|	[Total Equity and Liabilities]  cagr  5year	|
|	134	|	cagr	|	7year	|	[Total Equity and Liabilities]  cagr  7year	|
|	134	|	cagr	|	10year	|	[Total Equity and Liabilities]  cagr  10year	|
|	134	|	cagr	|	3year	|	[Total Equity and Liabilities]  cagr  3year	|
|	134	|	cagr	|	1year	|	[Total Equity and Liabilities]  cagr  1year	|
|	134	|	psh	|	last	|	[Total Equity and Liabilities]  psh	|
|	135	|	high	|	15year	|	[Gross profit]  high  15year	|
|	135	|	high	|	5year	|	[Gross profit]  high  5year	|
|	135	|	high	|	7year	|	[Gross profit]  high  7year	|
|	135	|	high	|	10year	|	[Gross profit]  high  10year	|
|	135	|	high	|	3year	|	[Gross profit]  high  3year	|
|	135	|	high	|	1year	|	[Gross profit]  high  1year	|
|	135	|	low	|	15year	|	[Gross profit]  low  15year	|
|	135	|	low	|	5year	|	[Gross profit]  low  5year	|
|	135	|	low	|	7year	|	[Gross profit]  low  7year	|
|	135	|	low	|	10year	|	[Gross profit]  low  10year	|
|	135	|	low	|	3year	|	[Gross profit]  low  3year	|
|	135	|	low	|	1year	|	[Gross profit]  low  1year	|
|	135	|	latest	|	last	|	[Gross profit]  latest	|
|	135	|	mean	|	15year	|	[Gross profit]  mean  15year	|
|	135	|	mean	|	5year	|	[Gross profit]  mean  5year	|
|	135	|	mean	|	7year	|	[Gross profit]  mean  7year	|
|	135	|	mean	|	10year	|	[Gross profit]  mean  10year	|
|	135	|	mean	|	3year	|	[Gross profit]  mean  3year	|
|	135	|	mean	|	1year	|	[Gross profit]  mean  1year	|
|	135	|	sum	|	15year	|	[Gross profit]  sum  15year	|
|	135	|	sum	|	5year	|	[Gross profit]  sum  5year	|
|	135	|	sum	|	7year	|	[Gross profit]  sum  7year	|
|	135	|	sum	|	10year	|	[Gross profit]  sum  10year	|
|	135	|	sum	|	3year	|	[Gross profit]  sum  3year	|
|	135	|	sum	|	1year	|	[Gross profit]  sum  1year	|
|	135	|	cagr	|	15year	|	[Gross profit]  cagr  15year	|
|	135	|	cagr	|	5year	|	[Gross profit]  cagr  5year	|
|	135	|	cagr	|	7year	|	[Gross profit]  cagr  7year	|
|	135	|	cagr	|	10year	|	[Gross profit]  cagr  10year	|
|	135	|	cagr	|	3year	|	[Gross profit]  cagr  3year	|
|	135	|	cagr	|	1year	|	[Gross profit]  cagr  1year	|
|	135	|	psh	|	last	|	[Gross profit]  psh	|
|	137	|	high	|	15year	|	[Total liabilities]  high  15year	|
|	137	|	high	|	5year	|	[Total liabilities]  high  5year	|
|	137	|	high	|	7year	|	[Total liabilities]  high  7year	|
|	137	|	high	|	10year	|	[Total liabilities]  high  10year	|
|	137	|	high	|	3year	|	[Total liabilities]  high  3year	|
|	137	|	high	|	1year	|	[Total liabilities]  high  1year	|
|	137	|	low	|	15year	|	[Total liabilities]  low  15year	|
|	137	|	low	|	5year	|	[Total liabilities]  low  5year	|
|	137	|	low	|	7year	|	[Total liabilities]  low  7year	|
|	137	|	low	|	10year	|	[Total liabilities]  low  10year	|
|	137	|	low	|	3year	|	[Total liabilities]  low  3year	|
|	137	|	low	|	1year	|	[Total liabilities]  low  1year	|
|	137	|	latest	|	last	|	[Total liabilities]  latest	|
|	137	|	mean	|	15year	|	[Total liabilities]  mean  15year	|
|	137	|	mean	|	5year	|	[Total liabilities]  mean  5year	|
|	137	|	mean	|	7year	|	[Total liabilities]  mean  7year	|
|	137	|	mean	|	10year	|	[Total liabilities]  mean  10year	|
|	137	|	mean	|	3year	|	[Total liabilities]  mean  3year	|
|	137	|	mean	|	1year	|	[Total liabilities]  mean  1year	|
|	137	|	sum	|	15year	|	[Total liabilities]  sum  15year	|
|	137	|	sum	|	5year	|	[Total liabilities]  sum  5year	|
|	137	|	sum	|	7year	|	[Total liabilities]  sum  7year	|
|	137	|	sum	|	10year	|	[Total liabilities]  sum  10year	|
|	137	|	sum	|	3year	|	[Total liabilities]  sum  3year	|
|	137	|	sum	|	1year	|	[Total liabilities]  sum  1year	|
|	137	|	cagr	|	15year	|	[Total liabilities]  cagr  15year	|
|	137	|	cagr	|	5year	|	[Total liabilities]  cagr  5year	|
|	137	|	cagr	|	7year	|	[Total liabilities]  cagr  7year	|
|	137	|	cagr	|	10year	|	[Total liabilities]  cagr  10year	|
|	137	|	cagr	|	3year	|	[Total liabilities]  cagr  3year	|
|	137	|	cagr	|	1year	|	[Total liabilities]  cagr  1year	|
|	137	|	psh	|	last	|	[Total liabilities]  psh	|
|	138	|	high	|	15year	|	[Cash flow - Financing ]  high  15year	|
|	138	|	high	|	5year	|	[Cash flow - Financing ]  high  5year	|
|	138	|	high	|	7year	|	[Cash flow - Financing ]  high  7year	|
|	138	|	high	|	10year	|	[Cash flow - Financing ]  high  10year	|
|	138	|	high	|	3year	|	[Cash flow - Financing ]  high  3year	|
|	138	|	high	|	1year	|	[Cash flow - Financing ]  high  1year	|
|	138	|	low	|	15year	|	[Cash flow - Financing ]  low  15year	|
|	138	|	low	|	5year	|	[Cash flow - Financing ]  low  5year	|
|	138	|	low	|	7year	|	[Cash flow - Financing ]  low  7year	|
|	138	|	low	|	10year	|	[Cash flow - Financing ]  low  10year	|
|	138	|	low	|	3year	|	[Cash flow - Financing ]  low  3year	|
|	138	|	low	|	1year	|	[Cash flow - Financing ]  low  1year	|
|	138	|	latest	|	last	|	[Cash flow - Financing ]  latest	|
|	138	|	mean	|	15year	|	[Cash flow - Financing ]  mean  15year	|
|	138	|	mean	|	5year	|	[Cash flow - Financing ]  mean  5year	|
|	138	|	mean	|	7year	|	[Cash flow - Financing ]  mean  7year	|
|	138	|	mean	|	10year	|	[Cash flow - Financing ]  mean  10year	|
|	138	|	mean	|	3year	|	[Cash flow - Financing ]  mean  3year	|
|	138	|	mean	|	1year	|	[Cash flow - Financing ]  mean  1year	|
|	138	|	sum	|	15year	|	[Cash flow - Financing ]  sum  15year	|
|	138	|	sum	|	5year	|	[Cash flow - Financing ]  sum  5year	|
|	138	|	sum	|	7year	|	[Cash flow - Financing ]  sum  7year	|
|	138	|	sum	|	10year	|	[Cash flow - Financing ]  sum  10year	|
|	138	|	sum	|	3year	|	[Cash flow - Financing ]  sum  3year	|
|	138	|	sum	|	1year	|	[Cash flow - Financing ]  sum  1year	|
|	138	|	cagr	|	15year	|	[Cash flow - Financing ]  cagr  15year	|
|	138	|	cagr	|	5year	|	[Cash flow - Financing ]  cagr  5year	|
|	138	|	cagr	|	7year	|	[Cash flow - Financing ]  cagr  7year	|
|	138	|	cagr	|	10year	|	[Cash flow - Financing ]  cagr  10year	|
|	138	|	cagr	|	3year	|	[Cash flow - Financing ]  cagr  3year	|
|	138	|	cagr	|	1year	|	[Cash flow - Financing ]  cagr  1year	|
|	138	|	psh	|	last	|	[Cash flow - Financing ]  psh	|
|	148	|	high	|	15year	|	[Ordinary Dividend Yield]  high  15year	|
|	148	|	high	|	5year	|	[Ordinary Dividend Yield]  high  5year	|
|	148	|	high	|	7year	|	[Ordinary Dividend Yield]  high  7year	|
|	148	|	high	|	10year	|	[Ordinary Dividend Yield]  high  10year	|
|	148	|	high	|	3year	|	[Ordinary Dividend Yield]  high  3year	|
|	148	|	high	|	1year	|	[Ordinary Dividend Yield]  high  1year	|
|	148	|	latest	|	last	|	[Ordinary Dividend Yield]  latest	|
|	148	|	low	|	15year	|	[Ordinary Dividend Yield]  low  15year	|
|	148	|	low	|	5year	|	[Ordinary Dividend Yield]  low  5year	|
|	148	|	low	|	7year	|	[Ordinary Dividend Yield]  low  7year	|
|	148	|	low	|	10year	|	[Ordinary Dividend Yield]  low  10year	|
|	148	|	low	|	3year	|	[Ordinary Dividend Yield]  low  3year	|
|	148	|	low	|	1year	|	[Ordinary Dividend Yield]  low  1year	|
|	148	|	mean	|	15year	|	[Ordinary Dividend Yield]  mean  15year	|
|	148	|	mean	|	5year	|	[Ordinary Dividend Yield]  mean  5year	|
|	148	|	mean	|	7year	|	[Ordinary Dividend Yield]  mean  7year	|
|	148	|	mean	|	10year	|	[Ordinary Dividend Yield]  mean  10year	|
|	148	|	mean	|	3year	|	[Ordinary Dividend Yield]  mean  3year	|
|	148	|	mean	|	1year	|	[Ordinary Dividend Yield]  mean  1year	|
|	148	|	sum	|	15year	|	[Ordinary Dividend Yield]  sum  15year	|
|	148	|	sum	|	5year	|	[Ordinary Dividend Yield]  sum  5year	|
|	148	|	sum	|	7year	|	[Ordinary Dividend Yield]  sum  7year	|
|	148	|	sum	|	10year	|	[Ordinary Dividend Yield]  sum  10year	|
|	148	|	sum	|	3year	|	[Ordinary Dividend Yield]  sum  3year	|
|	148	|	sum	|	1year	|	[Ordinary Dividend Yield]  sum  1year	|
|	148	|	cagr	|	15year	|	[Ordinary Dividend Yield]  cagr  15year	|
|	148	|	cagr	|	5year	|	[Ordinary Dividend Yield]  cagr  5year	|
|	148	|	cagr	|	7year	|	[Ordinary Dividend Yield]  cagr  7year	|
|	148	|	cagr	|	10year	|	[Ordinary Dividend Yield]  cagr  10year	|
|	148	|	cagr	|	3year	|	[Ordinary Dividend Yield]  cagr  3year	|
|	148	|	cagr	|	1year	|	[Ordinary Dividend Yield]  cagr  1year	|
|	15	|	high	|	15year	|	[EV/S]  high  15year	|
|	15	|	high	|	5year	|	[EV/S]  high  5year	|
|	15	|	high	|	7year	|	[EV/S]  high  7year	|
|	15	|	high	|	10year	|	[EV/S]  high  10year	|
|	15	|	high	|	3year	|	[EV/S]  high  3year	|
|	15	|	high	|	1year	|	[EV/S]  high  1year	|
|	15	|	latest	|	last	|	[EV/S]  latest	|
|	15	|	low	|	15year	|	[EV/S]  low  15year	|
|	15	|	low	|	5year	|	[EV/S]  low  5year	|
|	15	|	low	|	7year	|	[EV/S]  low  7year	|
|	15	|	low	|	10year	|	[EV/S]  low  10year	|
|	15	|	low	|	3year	|	[EV/S]  low  3year	|
|	15	|	low	|	1year	|	[EV/S]  low  1year	|
|	15	|	mean	|	15year	|	[EV/S]  mean  15year	|
|	15	|	mean	|	5year	|	[EV/S]  mean  5year	|
|	15	|	mean	|	7year	|	[EV/S]  mean  7year	|
|	15	|	mean	|	10year	|	[EV/S]  mean  10year	|
|	15	|	mean	|	3year	|	[EV/S]  mean  3year	|
|	15	|	mean	|	1year	|	[EV/S]  mean  1year	|
|	15	|	cagr	|	15year	|	[EV/S]  cagr  15year	|
|	15	|	cagr	|	5year	|	[EV/S]  cagr  5year	|
|	15	|	cagr	|	7year	|	[EV/S]  cagr  7year	|
|	15	|	cagr	|	10year	|	[EV/S]  cagr  10year	|
|	15	|	cagr	|	3year	|	[EV/S]  cagr  3year	|
|	15	|	cagr	|	1year	|	[EV/S]  cagr  1year	|
|	151	|	default	|	last	|	[Stock price] lastest close	|
|	151	|	return	|	1day	|	[Stock price] Performance 1day	|
|	151	|	return	|	15year	|	[Stock price] Performance 15year	|
|	151	|	return	|	5year	|	[Stock price] Performance 5year	|
|	151	|	return	|	1month	|	[Stock price] Performance 1month	|
|	151	|	return	|	7year	|	[Stock price] Performance 7year	|
|	151	|	return	|	6month	|	[Stock price] Performance 6month	|
|	151	|	return	|	10year	|	[Stock price] Performance 10year	|
|	151	|	return	|	3month	|	[Stock price] Performance 3month	|
|	151	|	return	|	3year	|	[Stock price] Performance 3year	|
|	151	|	return	|	1week	|	[Stock price] Performance 1week	|
|	151	|	return	|	1year	|	[Stock price] Performance 1year	|
|	152	|	default	|	15year	|	[Stock price] Total return 15year	|
|	152	|	default	|	5year	|	[Stock price] Total return 5year	|
|	152	|	default	|	7year	|	[Stock price] Total return 7year	|
|	152	|	default	|	10year	|	[Stock price] Total return 10year	|
|	152	|	default	|	3year	|	[Stock price] Total return 3year	|
|	152	|	default	|	1year	|	[Stock price] Total return 1year	|
|	153	|	default	|	1day	|	[Latest Price / High-Low]    1day	|
|	153	|	default	|	5year	|	[Latest Price / High-Low]    5year	|
|	153	|	default	|	1month	|	[Latest Price / High-Low]    1month	|
|	153	|	default	|	6month	|	[Latest Price / High-Low]    6month	|
|	153	|	default	|	3month	|	[Latest Price / High-Low]    3month	|
|	153	|	default	|	3year	|	[Latest Price / High-Low]    3year	|
|	153	|	default	|	1week	|	[Latest Price / High-Low]    1week	|
|	153	|	default	|	1year	|	[Latest Price / High-Low]    1year	|
|	153	|	high	|	1day	|	[Stock price] lastest high	|
|	153	|	high	|	5year	|	[Stock price] high 5year	|
|	153	|	high	|	1month	|	[Stock price] high 1month	|
|	153	|	high	|	6month	|	[Stock price] high 6month	|
|	153	|	high	|	3month	|	[Stock price] high 3month	|
|	153	|	high	|	3year	|	[Stock price] high 3year	|
|	153	|	high	|	1week	|	[Stock price] high 1week	|
|	153	|	high	|	1year	|	[Stock price] high 1 year	|
|	153	|	low	|	1day	|	[Stock price] lastest low	|
|	153	|	low	|	5year	|	[Stock price] low 5 year	|
|	153	|	low	|	1month	|	[Stock price] low 1 month	|
|	153	|	low	|	6month	|	[Stock price] low 6month	|
|	153	|	low	|	3month	|	[Stock price] low 3 month	|
|	153	|	low	|	3year	|	[Stock price] low 3year	|
|	153	|	low	|	1week	|	[Stock price] low 1week	|
|	153	|	low	|	1year	|	[Stock price] low 1year	|
|	311	|	default	|	50day	|	[Volatility H-L %]    50day	|
|	311	|	default	|	100day	|	[Volatility H-L %]    100day	|
|	311	|	default	|	10day	|	[Volatility H-L %]    10day	|
|	311	|	default	|	30day	|	[Volatility H-L %]    30day	|
|	311	|	default	|	20day	|	[Volatility H-L %]    20day	|
|	312	|	default	|	50day	|	[Volatility Standard deviation]  50day	|
|	312	|	default	|	100day	|	[Volatility Standard deviation]  100day	|
|	312	|	default	|	10day	|	[Volatility Standard deviation]  10day	|
|	312	|	default	|	30day	|	[Volatility Standard deviation]  30day	|
|	312	|	default	|	20day	|	[Volatility Standard deviation]  20day	|
|	313	|	mean	|	last	|	[Volume] latest	|
|	313	|	mean	|	50day	|	[Volume]  mean  50day	|
|	313	|	mean	|	5day	|	[Volume]  mean  5day	|
|	313	|	mean	|	100day	|	[Volume]  mean  100day	|
|	313	|	mean	|	10day	|	[Volume]  mean  10day	|
|	313	|	mean	|	20day	|	[Volume]  mean  20day	|
|	314	|	growth	|	50day	|	[Volume] trend 50day	|
|	314	|	growth	|	5day	|	[Volume] trend 5day	|
|	314	|	growth	|	100day	|	[Volume] trend 100day	|
|	314	|	growth	|	10day	|	[Volume] trend 10day	|
|	314	|	growth	|	20day	|	[Volume] trend 20day	|
|	315	|	diff	|	1day	|	[Price Gap] down 1day	|
|	315	|	diff	|	50day	|	[Price Gap] down 50day	|
|	315	|	diff	|	5day	|	[Price Gap] down 5day	|
|	315	|	diff	|	100day	|	[Price Gap] down 100day	|
|	315	|	diff	|	10day	|	[Price Gap] down 10day	|
|	315	|	diff	|	30day	|	[Price Gap] down 30day	|
|	316	|	diff	|	1day	|	[Price Gap] up 1day	|
|	316	|	diff	|	50day	|	[Price Gap] up 50day	|
|	316	|	diff	|	5day	|	[Price Gap] up 5day	|
|	316	|	diff	|	100day	|	[Price Gap] up 100day	|
|	316	|	diff	|	10day	|	[Price Gap] up 10day	|
|	316	|	diff	|	30day	|	[Price Gap] up 30day	|
|	317	|	mean	|	50day	|	[Moving Average]  mean  50day	|
|	317	|	mean	|	5day	|	[Moving Average]  mean  5day	|
|	317	|	mean	|	100day	|	[Moving Average]  mean  100day	|
|	317	|	mean	|	70day	|	[Moving Average]  mean  70day	|
|	317	|	mean	|	10day	|	[Moving Average]  mean  10day	|
|	317	|	mean	|	20day	|	[Moving Average]  mean  20day	|
|	317	|	mean	|	200day	|	[Moving Average]  mean  200day	|
|	318	|	diff	|	50day	|	[Last Stock Price / MA]  diff  50day	|
|	318	|	diff	|	5day	|	[Last Stock Price / MA]  diff  5day	|
|	318	|	diff	|	100day	|	[Last Stock Price / MA]  diff  100day	|
|	318	|	diff	|	70day	|	[Last Stock Price / MA]  diff  70day	|
|	318	|	diff	|	10day	|	[Last Stock Price / MA]  diff  10day	|
|	318	|	diff	|	20day	|	[Last Stock Price / MA]  diff  20day	|
|	318	|	diff	|	200day	|	[Last Stock Price / MA]  diff  200day	|
|	158	|	diff	|	ma20ma50	|	[MA / MA]  diff  ma20ma50	|
|	158	|	diff	|	ma20ma70	|	[MA / MA]  diff  ma20ma70	|
|	158	|	diff	|	ma50ma200	|	[MA / MA]  diff  ma50ma200	|
|	158	|	diff	|	ma5ma20	|	[MA / MA]  diff  ma5ma20	|
|	159	|	default	|	last	|	[RSI] 14day	|
|	16	|	high	|	15year	|	[E/EV (%)]  high  15year	|
|	16	|	high	|	5year	|	[E/EV (%)]  high  5year	|
|	16	|	high	|	7year	|	[E/EV (%)]  high  7year	|
|	16	|	high	|	10year	|	[E/EV (%)]  high  10year	|
|	16	|	high	|	3year	|	[E/EV (%)]  high  3year	|
|	16	|	high	|	1year	|	[E/EV (%)]  high  1year	|
|	16	|	latest	|	last	|	[E/EV (%)]  latest	|
|	16	|	low	|	15year	|	[E/EV (%)]  low  15year	|
|	16	|	low	|	5year	|	[E/EV (%)]  low  5year	|
|	16	|	low	|	7year	|	[E/EV (%)]  low  7year	|
|	16	|	low	|	10year	|	[E/EV (%)]  low  10year	|
|	16	|	low	|	3year	|	[E/EV (%)]  low  3year	|
|	16	|	low	|	1year	|	[E/EV (%)]  low  1year	|
|	16	|	mean	|	15year	|	[E/EV (%)]  mean  15year	|
|	16	|	mean	|	5year	|	[E/EV (%)]  mean  5year	|
|	16	|	mean	|	7year	|	[E/EV (%)]  mean  7year	|
|	16	|	mean	|	10year	|	[E/EV (%)]  mean  10year	|
|	16	|	mean	|	3year	|	[E/EV (%)]  mean  3year	|
|	16	|	mean	|	1year	|	[E/EV (%)]  mean  1year	|
|	16	|	cagr	|	15year	|	[E/EV (%)]  cagr  15year	|
|	16	|	cagr	|	5year	|	[E/EV (%)]  cagr  5year	|
|	16	|	cagr	|	7year	|	[E/EV (%)]  cagr  7year	|
|	16	|	cagr	|	10year	|	[E/EV (%)]  cagr  10year	|
|	16	|	cagr	|	3year	|	[E/EV (%)]  cagr  3year	|
|	16	|	cagr	|	1year	|	[E/EV (%)]  cagr  1year	|
|	160	|	trend	|	1day	|	[RSI]  trend  1day	|
|	160	|	trend	|	5day	|	[RSI]  trend  5day	|
|	160	|	trend	|	7day	|	[RSI]  trend  7day	|
|	160	|	trend	|	3day	|	[RSI]  trend  3day	|
|	161	|	mean	|	last	|	[Bollinger band]  middle	|
|	161	|	diff	|	last	|	[Bollinger band]  distance	|
|	161	|	over	|	last	|	[Bollinger band]  over	|
|	161	|	under	|	last	|	[Bollinger band]  under	|
|	321	|	diff	|	last	|	[Bollinger band]  diff	|
|	322	|	diff	|	last	|	[Last Stock Price / BB]  diff	|
|	163	|	rank	|	last	|	[Magic Formula]  rank	|
|	164	|	point	|	last	|	[Graham Strategy]  point 	|
|	165	|	point	|	last	|	[Dividend strategy]  point	|
|	307	|	default	|	last	|	[Adj. NCAV / share]	|
|	308	|	default	|	last	|	[NCAV/share]	|
|	309	|	default	|	last	|	[Adj. Price / NCAV]	|
|	310	|	default	|	last	|	[Price/NCAV]	|
|	167	|	point	|	last	|	[F-Score]  point	|
|	168	|	default	|	last	|	[Listing history] months	|
|	169	|	return	|	1day	|	[Stock price]  Relative performance  1day	|
|	169	|	return	|	15year	|	[Stock price]  Relative performance  15year	|
|	169	|	return	|	5year	|	[Stock price]  Relative performance  5year	|
|	169	|	return	|	1month	|	[Stock price]  Relative performance  1month	|
|	169	|	return	|	7year	|	[Stock price]  Relative performance  7year	|
|	169	|	return	|	6month	|	[Stock price]  Relative performance  6month	|
|	169	|	return	|	10year	|	[Stock price]  Relative performance  10year	|
|	169	|	return	|	3month	|	[Stock price]  Relative performance  3month	|
|	169	|	return	|	3year	|	[Stock price]  Relative performance  3year	|
|	169	|	return	|	1week	|	[Stock price]  Relative performance  1week	|
|	169	|	return	|	1year	|	[Stock price]  Relative performance  1year	|
|	17	|	high	|	15year	|	[EBIT/EV (%)]  high  15year	|
|	17	|	high	|	5year	|	[EBIT/EV (%)]  high  5year	|
|	17	|	high	|	7year	|	[EBIT/EV (%)]  high  7year	|
|	17	|	high	|	10year	|	[EBIT/EV (%)]  high  10year	|
|	17	|	high	|	3year	|	[EBIT/EV (%)]  high  3year	|
|	17	|	high	|	1year	|	[EBIT/EV (%)]  high  1year	|
|	17	|	latest	|	last	|	[EBIT/EV (%)]  latest	|
|	17	|	low	|	15year	|	[EBIT/EV (%)]  low  15year	|
|	17	|	low	|	5year	|	[EBIT/EV (%)]  low  5year	|
|	17	|	low	|	7year	|	[EBIT/EV (%)]  low  7year	|
|	17	|	low	|	10year	|	[EBIT/EV (%)]  low  10year	|
|	17	|	low	|	3year	|	[EBIT/EV (%)]  low  3year	|
|	17	|	low	|	1year	|	[EBIT/EV (%)]  low  1year	|
|	17	|	mean	|	15year	|	[EBIT/EV (%)]  mean  15year	|
|	17	|	mean	|	5year	|	[EBIT/EV (%)]  mean  5year	|
|	17	|	mean	|	7year	|	[EBIT/EV (%)]  mean  7year	|
|	17	|	mean	|	10year	|	[EBIT/EV (%)]  mean  10year	|
|	17	|	mean	|	3year	|	[EBIT/EV (%)]  mean  3year	|
|	17	|	mean	|	1year	|	[EBIT/EV (%)]  mean  1year	|
|	17	|	cagr	|	15year	|	[EBIT/EV (%)]  cagr  15year	|
|	17	|	cagr	|	5year	|	[EBIT/EV (%)]  cagr  5year	|
|	17	|	cagr	|	7year	|	[EBIT/EV (%)]  cagr  7year	|
|	17	|	cagr	|	10year	|	[EBIT/EV (%)]  cagr  10year	|
|	17	|	cagr	|	3year	|	[EBIT/EV (%)]  cagr  3year	|
|	17	|	cagr	|	1year	|	[EBIT/EV (%)]  cagr  1year	|
|	170	|	diff	|	1day	|	[Volume]  Relative volume  1day	|
|	170	|	diff	|	50day	|	[Volume]  Relative volume  50day	|
|	170	|	diff	|	5day	|	[Volume]  Relative volume  5day	|
|	170	|	diff	|	10day	|	[Volume]  Relative volume  10day	|
|	170	|	diff	|	20day	|	[Volume]  Relative volume  20day	|
|	171	|	sum	|	last	|	[F-Score & Graham]  sum	|
|	172	|	sum	|	last	|	[F-Score & Dividend]  sum	|
|	173	|	sum	|	last	|	[F-Score & Graham & Dividend]  sum	|
|	174	|	stabil	|	15year	|	[Earnings]   stabil  15year	|
|	174	|	stabil	|	5year	|	[Earnings]   stabil  5year	|
|	174	|	stabil	|	7year	|	[Earnings]   stabil  7year	|
|	174	|	stabil	|	10year	|	[Earnings]   stabil  10year	|
|	174	|	stabil	|	3year	|	[Earnings]   stabil  3year	|
|	175	|	stabil	|	15year	|	[EBIT]  stabil  15year	|
|	175	|	stabil	|	5year	|	[EBIT]  stabil  5year	|
|	175	|	stabil	|	7year	|	[EBIT]  stabil  7year	|
|	175	|	stabil	|	10year	|	[EBIT]  stabil  10year	|
|	175	|	stabil	|	3year	|	[EBIT]  stabil  3year	|
|	176	|	stabil	|	15year	|	[EBITDA]  stabil  15year	|
|	176	|	stabil	|	5year	|	[EBITDA]  stabil  5year	|
|	176	|	stabil	|	7year	|	[EBITDA]  stabil  7year	|
|	176	|	stabil	|	10year	|	[EBITDA]  stabil  10year	|
|	176	|	stabil	|	3year	|	[EBITDA]  stabil  3year	|
|	177	|	stabil	|	15year	|	[Dividends]   stabil  15year	|
|	177	|	stabil	|	5year	|	[Dividends]   stabil  5year	|
|	177	|	stabil	|	7year	|	[Dividends]   stabil  7year	|
|	177	|	stabil	|	10year	|	[Dividends]   stabil  10year	|
|	177	|	stabil	|	3year	|	[Dividends]   stabil  3year	|
|	178	|	stabil	|	15year	|	[Cash Flow Stability]  stabil  15year	|
|	178	|	stabil	|	5year	|	[Cash Flow Stability]  stabil  5year	|
|	178	|	stabil	|	7year	|	[Cash Flow Stability]  stabil  7year	|
|	178	|	stabil	|	10year	|	[Cash Flow Stability]  stabil  10year	|
|	178	|	stabil	|	3year	|	[Cash Flow Stability]  stabil  3year	|
|	179	|	stabil	|	15year	|	[Free Cash Flow]  stabil  15year	|
|	179	|	stabil	|	5year	|	[Free Cash Flow]  stabil  5year	|
|	179	|	stabil	|	7year	|	[Free Cash Flow]  stabil  7year	|
|	179	|	stabil	|	10year	|	[Free Cash Flow]  stabil  10year	|
|	179	|	stabil	|	3year	|	[Free Cash Flow]  stabil  3year	|
|	18	|	high	|	15year	|	[P/B-tang]  high  15year	|
|	18	|	high	|	5year	|	[P/B-tang]  high  5year	|
|	18	|	high	|	7year	|	[P/B-tang]  high  7year	|
|	18	|	high	|	10year	|	[P/B-tang]  high  10year	|
|	18	|	high	|	3year	|	[P/B-tang]  high  3year	|
|	18	|	high	|	1year	|	[P/B-tang]  high  1year	|
|	18	|	latest	|	last	|	[P/B-tang]  latest	|
|	18	|	low	|	15year	|	[P/B-tang]  low  15year	|
|	18	|	low	|	5year	|	[P/B-tang]  low  5year	|
|	18	|	low	|	7year	|	[P/B-tang]  low  7year	|
|	18	|	low	|	10year	|	[P/B-tang]  low  10year	|
|	18	|	low	|	3year	|	[P/B-tang]  low  3year	|
|	18	|	low	|	1year	|	[P/B-tang]  low  1year	|
|	18	|	mean	|	15year	|	[P/B-tang]  mean  15year	|
|	18	|	mean	|	5year	|	[P/B-tang]  mean  5year	|
|	18	|	mean	|	7year	|	[P/B-tang]  mean  7year	|
|	18	|	mean	|	10year	|	[P/B-tang]  mean  10year	|
|	18	|	mean	|	3year	|	[P/B-tang]  mean  3year	|
|	18	|	mean	|	1year	|	[P/B-tang]  mean  1year	|
|	18	|	cagr	|	15year	|	[P/B-tang]  cagr  15year	|
|	18	|	cagr	|	5year	|	[P/B-tang]  cagr  5year	|
|	18	|	cagr	|	7year	|	[P/B-tang]  cagr  7year	|
|	18	|	cagr	|	10year	|	[P/B-tang]  cagr  10year	|
|	18	|	cagr	|	3year	|	[P/B-tang]  cagr  3year	|
|	18	|	cagr	|	1year	|	[P/B-tang]  cagr  1year	|
|	180	|	default	|	last	|	[Number of days to next report]	|
|	181	|	default	|	last	|	[Number of days after update]	|
|	19	|	high	|	15year	|	[PEG]  high  15year	|
|	19	|	high	|	5year	|	[PEG]  high  5year	|
|	19	|	high	|	7year	|	[PEG]  high  7year	|
|	19	|	high	|	10year	|	[PEG]  high  10year	|
|	19	|	high	|	3year	|	[PEG]  high  3year	|
|	19	|	high	|	1year	|	[PEG]  high  1year	|
|	19	|	latest	|	last	|	[PEG]  latest	|
|	19	|	low	|	15year	|	[PEG]  low  15year	|
|	19	|	low	|	5year	|	[PEG]  low  5year	|
|	19	|	low	|	7year	|	[PEG]  low  7year	|
|	19	|	low	|	10year	|	[PEG]  low  10year	|
|	19	|	low	|	3year	|	[PEG]  low  3year	|
|	19	|	low	|	1year	|	[PEG]  low  1year	|
|	19	|	mean	|	15year	|	[PEG]  mean  15year	|
|	19	|	mean	|	5year	|	[PEG]  mean  5year	|
|	19	|	mean	|	7year	|	[PEG]  mean  7year	|
|	19	|	mean	|	10year	|	[PEG]  mean  10year	|
|	19	|	mean	|	3year	|	[PEG]  mean  3year	|
|	19	|	mean	|	1year	|	[PEG]  mean  1year	|
|	19	|	cagr	|	15year	|	[PEG]  cagr  15year	|
|	19	|	cagr	|	5year	|	[PEG]  cagr  5year	|
|	19	|	cagr	|	7year	|	[PEG]  cagr  7year	|
|	19	|	cagr	|	10year	|	[PEG]  cagr  10year	|
|	19	|	cagr	|	3year	|	[PEG]  cagr  3year	|
|	19	|	cagr	|	1year	|	[PEG]  cagr  1year	|
|	190	|	rank	|	last	|	[Net-nets]  rank	|
|	2	|	high	|	15year	|	[P/E]  high  15year	|
|	2	|	high	|	5year	|	[P/E]  high  5year	|
|	2	|	high	|	7year	|	[P/E]  high  7year	|
|	2	|	high	|	10year	|	[P/E]  high  10year	|
|	2	|	high	|	3year	|	[P/E]  high  3year	|
|	2	|	high	|	1year	|	[P/E]  high  1year	|
|	2	|	latest	|	last	|	[P/E]  latest	|
|	2	|	low	|	15year	|	[P/E]  low  15year	|
|	2	|	low	|	5year	|	[P/E]  low  5year	|
|	2	|	low	|	7year	|	[P/E]  low  7year	|
|	2	|	low	|	10year	|	[P/E]  low  10year	|
|	2	|	low	|	3year	|	[P/E]  low  3year	|
|	2	|	low	|	1year	|	[P/E]  low  1year	|
|	2	|	mean	|	15year	|	[P/E]  mean  15year	|
|	2	|	mean	|	5year	|	[P/E]  mean  5year	|
|	2	|	mean	|	7year	|	[P/E]  mean  7year	|
|	2	|	mean	|	10year	|	[P/E]  mean  10year	|
|	2	|	mean	|	3year	|	[P/E]  mean  3year	|
|	2	|	mean	|	1year	|	[P/E]  mean  1year	|
|	2	|	cagr	|	15year	|	[P/E]  cagr  15year	|
|	2	|	cagr	|	5year	|	[P/E]  cagr  5year	|
|	2	|	cagr	|	7year	|	[P/E]  cagr  7year	|
|	2	|	cagr	|	10year	|	[P/E]  cagr  10year	|
|	2	|	cagr	|	3year	|	[P/E]  cagr  3year	|
|	2	|	cagr	|	1year	|	[P/E]  cagr  1year	|
|	20	|	high	|	15year	|	[Dividend Payout]  high  15year	|
|	20	|	high	|	5year	|	[Dividend Payout]  high  5year	|
|	20	|	high	|	7year	|	[Dividend Payout]  high  7year	|
|	20	|	high	|	10year	|	[Dividend Payout]  high  10year	|
|	20	|	high	|	3year	|	[Dividend Payout]  high  3year	|
|	20	|	high	|	1year	|	[Dividend Payout]  high  1year	|
|	20	|	latest	|	last	|	[Dividend Payout]  latest	|
|	20	|	low	|	15year	|	[Dividend Payout]  low  15year	|
|	20	|	low	|	5year	|	[Dividend Payout]  low  5year	|
|	20	|	low	|	7year	|	[Dividend Payout]  low  7year	|
|	20	|	low	|	10year	|	[Dividend Payout]  low  10year	|
|	20	|	low	|	3year	|	[Dividend Payout]  low  3year	|
|	20	|	low	|	1year	|	[Dividend Payout]  low  1year	|
|	20	|	mean	|	15year	|	[Dividend Payout]  mean  15year	|
|	20	|	mean	|	5year	|	[Dividend Payout]  mean  5year	|
|	20	|	mean	|	7year	|	[Dividend Payout]  mean  7year	|
|	20	|	mean	|	10year	|	[Dividend Payout]  mean  10year	|
|	20	|	mean	|	3year	|	[Dividend Payout]  mean  3year	|
|	20	|	mean	|	1year	|	[Dividend Payout]  mean  1year	|
|	20	|	cagr	|	15year	|	[Dividend Payout]  cagr  15year	|
|	20	|	cagr	|	5year	|	[Dividend Payout]  cagr  5year	|
|	20	|	cagr	|	7year	|	[Dividend Payout]  cagr  7year	|
|	20	|	cagr	|	10year	|	[Dividend Payout]  cagr  10year	|
|	20	|	cagr	|	3year	|	[Dividend Payout]  cagr  3year	|
|	20	|	cagr	|	1year	|	[Dividend Payout]  cagr  1year	|
|	201	|	latest	|	last	|	[Next Reportdate]  latest	|
|	202	|	latest	|	last	|	[Updated Reportdate]  latest	|
|	203	|	latest	|	last	|	[OMXS30 Stockholm]  latest	|
|	204	|	latest	|	last	|	[OMXH25 Helsingfors]  latest	|
|	205	|	latest	|	last	|	[OMXC20 Köpenhamn]  latest	|
|	206	|	latest	|	last	|	[OSEBX25 Oslo]  latest	|
|	207	|	latest	|	last	|	[Short-Selling]  latest	|
|	208	|	mean	|	last	|	[Short-Selling]  average 1 week	|
|	209	|	mean	|	last	|	[Short-Selling]  average 2 weeks	|
|	21	|	sum	|	15year	|	[YieldOnCost]  sum  15year	|
|	21	|	sum	|	5year	|	[YieldOnCost]  sum  5year	|
|	21	|	sum	|	7year	|	[YieldOnCost]  sum  7year	|
|	21	|	sum	|	10year	|	[YieldOnCost]  sum  10year	|
|	21	|	sum	|	3year	|	[YieldOnCost]  sum  3year	|
|	21	|	sum	|	1year	|	[YieldOnCost]  sum  1year	|
|	210	|	mean	|	last	|	[Short-Selling]  average 1 months	|
|	211	|	diff	|	last	|	[Short-Selling]  change 1 week	|
|	212	|	diff	|	last	|	[Short-Selling]  change 1 months	|
|	213	|	sum	|	last	|	[Buyback] 1 month 	|
|	214	|	sum	|	last	|	[Buyback] 3 months	|
|	215	|	sum	|	last	|	[Buyback] 1 year	|
|	216	|	latest	|	last	|	[Investor]  holdings	|
|	217	|	latest	|	last	|	[Industrivärden]  holdings	|
|	218	|	latest	|	last	|	[Lundbergs]  holdings	|
|	219	|	latest	|	last	|	[Kinnevik]  holdings	|
|	220	|	latest	|	last	|	[Latour]  holdings	|
|	221	|	latest	|	last	|	[Svolder]  holdings	|
|	223	|	latest	|	last	|	[Creades]  holdings	|
|	224	|	latest	|	last	|	[Öresund]  holdings	|
|	225	|	latest	|	last	|	[Traction]  holdings	|
|	226	|	latest	|	last	|	[AllBright]  latest	|
|	227	|	latest	|	last	|	[AllBright]  previous	|
|	228	|	diff	|	last	|	[AllBright]  change	|
|	229	|	latest	|	last	|	[Insider] buy 1 week	|
|	23	|	latest	|	last	|	[FCF growth]  latest	|
|	23	|	quarter	|	last	|	[FCF growth]  quarter	|
|	23	|	mean	|	15year	|	[FCF growth]  mean  15year	|
|	23	|	mean	|	5year	|	[FCF growth]  mean  5year	|
|	23	|	mean	|	7year	|	[FCF growth]  mean  7year	|
|	23	|	mean	|	10year	|	[FCF growth]  mean  10year	|
|	23	|	mean	|	3year	|	[FCF growth]  mean  3year	|
|	23	|	mean	|	1year	|	[FCF growth]  mean  1year	|
|	23	|	cagr	|	15year	|	[FCF growth]  cagr  15year	|
|	23	|	cagr	|	5year	|	[FCF growth]  cagr  5year	|
|	23	|	cagr	|	7year	|	[FCF growth]  cagr  7year	|
|	23	|	cagr	|	10year	|	[FCF growth]  cagr  10year	|
|	23	|	cagr	|	3year	|	[FCF growth]  cagr  3year	|
|	23	|	cagr	|	1year	|	[FCF growth]  cagr  1year	|
|	230	|	latest	|	last	|	[Insider] buy 1 month	|
|	231	|	latest	|	last	|	[Insider] buy 3 months	|
|	232	|	latest	|	last	|	[Insider] buy 1 year	|
|	233	|	latest	|	last	|	[Insider] sell 1 week	|
|	234	|	latest	|	last	|	[Insider] sell 1 month	|
|	235	|	latest	|	last	|	[Insider] sell 3 months	|
|	236	|	latest	|	last	|	[Insider] sell 1 year	|
|	237	|	latest	|	last	|	[Insider] net 1 week	|
|	238	|	latest	|	last	|	[Insider] net 1 month	|
|	239	|	latest	|	last	|	[Insider] net 3 months	|
|	24	|	latest	|	last	|	[FCF margin]  latest	|
|	24	|	mean	|	15year	|	[FCF margin]  mean  15year	|
|	24	|	mean	|	5year	|	[FCF margin]  mean  5year	|
|	24	|	mean	|	7year	|	[FCF margin]  mean  7year	|
|	24	|	mean	|	10year	|	[FCF margin]  mean  10year	|
|	24	|	mean	|	3year	|	[FCF margin]  mean  3year	|
|	24	|	mean	|	1year	|	[FCF margin]  mean  1year	|
|	24	|	cagr	|	15year	|	[FCF margin]  cagr  15year	|
|	24	|	cagr	|	5year	|	[FCF margin]  cagr  5year	|
|	24	|	cagr	|	7year	|	[FCF margin]  cagr  7year	|
|	24	|	cagr	|	10year	|	[FCF margin]  cagr  10year	|
|	24	|	cagr	|	3year	|	[FCF margin]  cagr  3year	|
|	24	|	cagr	|	1year	|	[FCF margin]  cagr  1year	|
|	240	|	latest	|	last	|	[Insider] net 1 year	|
|	241	|	latest	|	last	|	[Shareholders]  largest holders	|
|	242	|	latest	|	last	|	[Shareholders]  second largest 	|
|	243	|	latest	|	last	|	[Shareholders]  third largest	|
|	244	|	latest	|	last	|	[Shareholders]  largest holders votes	|
|	245	|	latest	|	last	|	[Shareholders]  second largest votes	|
|	246	|	latest	|	last	|	[Shareholders]  third largest votes	|
|	247	|	latest	|	last	|	[Shareholders]  largest holders name	|
|	248	|	latest	|	last	|	[Shareholders]  second largest name	|
|	249	|	latest	|	last	|	[Shareholders]  third largest name	|
|	25	|	high	|	15year	|	[Capex %]  high  15year	|
|	25	|	high	|	5year	|	[Capex %]  high  5year	|
|	25	|	high	|	7year	|	[Capex %]  high  7year	|
|	25	|	high	|	10year	|	[Capex %]  high  10year	|
|	25	|	high	|	3year	|	[Capex %]  high  3year	|
|	25	|	high	|	1year	|	[Capex %]  high  1year	|
|	25	|	latest	|	last	|	[Capex %]  latest	|
|	25	|	low	|	15year	|	[Capex %]  low  15year	|
|	25	|	low	|	5year	|	[Capex %]  low  5year	|
|	25	|	low	|	7year	|	[Capex %]  low  7year	|
|	25	|	low	|	10year	|	[Capex %]  low  10year	|
|	25	|	low	|	3year	|	[Capex %]  low  3year	|
|	25	|	low	|	1year	|	[Capex %]  low  1year	|
|	25	|	mean	|	15year	|	[Capex %]  mean  15year	|
|	25	|	mean	|	5year	|	[Capex %]  mean  5year	|
|	25	|	mean	|	7year	|	[Capex %]  mean  7year	|
|	25	|	mean	|	10year	|	[Capex %]  mean  10year	|
|	25	|	mean	|	3year	|	[Capex %]  mean  3year	|
|	25	|	mean	|	1year	|	[Capex %]  mean  1year	|
|	25	|	cagr	|	15year	|	[Capex %]  cagr  15year	|
|	25	|	cagr	|	5year	|	[Capex %]  cagr  5year	|
|	25	|	cagr	|	7year	|	[Capex %]  cagr  7year	|
|	25	|	cagr	|	10year	|	[Capex %]  cagr  10year	|
|	25	|	cagr	|	3year	|	[Capex %]  cagr  3year	|
|	25	|	cagr	|	1year	|	[Capex %]  cagr  1year	|
|	250	|	latest	|	last	|	[Lannebo Sweden]  holdings	|
|	251	|	diff	|	last	|	[Lannebo Sweden]  change	|
|	252	|	latest	|	last	|	[Lannebo Smallcap]   holdings	|
|	253	|	diff	|	last	|	[Lannebo Smallcap]   change	|
|	254	|	latest	|	last	|	[Carnegie Sweden] holdings	|
|	255	|	diff	|	last	|	[Carnegie Sweden]  change	|
|	256	|	latest	|	last	|	[Carnegie Smallcap]  holdings	|
|	257	|	diff	|	last	|	[Carnegie Smallcap]  change	|
|	258	|	latest	|	last	|	[Didner & Gerge Aktiefond]  holdings	|
|	259	|	diff	|	last	|	[Didner & Gerge Aktiefond]  change	|
|	26	|	high	|	15year	|	[Dividend/FCF]  high  15year	|
|	26	|	high	|	5year	|	[Dividend/FCF]  high  5year	|
|	26	|	high	|	7year	|	[Dividend/FCF]  high  7year	|
|	26	|	high	|	10year	|	[Dividend/FCF]  high  10year	|
|	26	|	high	|	3year	|	[Dividend/FCF]  high  3year	|
|	26	|	high	|	1year	|	[Dividend/FCF]  high  1year	|
|	26	|	latest	|	last	|	[Dividend/FCF]  latest	|
|	26	|	low	|	15year	|	[Dividend/FCF]  low  15year	|
|	26	|	low	|	5year	|	[Dividend/FCF]  low  5year	|
|	26	|	low	|	7year	|	[Dividend/FCF]  low  7year	|
|	26	|	low	|	10year	|	[Dividend/FCF]  low  10year	|
|	26	|	low	|	3year	|	[Dividend/FCF]  low  3year	|
|	26	|	low	|	1year	|	[Dividend/FCF]  low  1year	|
|	26	|	mean	|	15year	|	[Dividend/FCF]  mean  15year	|
|	26	|	mean	|	5year	|	[Dividend/FCF]  mean  5year	|
|	26	|	mean	|	7year	|	[Dividend/FCF]  mean  7year	|
|	26	|	mean	|	10year	|	[Dividend/FCF]  mean  10year	|
|	26	|	mean	|	3year	|	[Dividend/FCF]  mean  3year	|
|	26	|	mean	|	1year	|	[Dividend/FCF]  mean  1year	|
|	26	|	cagr	|	15year	|	[Dividend/FCF]  cagr  15year	|
|	26	|	cagr	|	5year	|	[Dividend/FCF]  cagr  5year	|
|	26	|	cagr	|	7year	|	[Dividend/FCF]  cagr  7year	|
|	26	|	cagr	|	10year	|	[Dividend/FCF]  cagr  10year	|
|	26	|	cagr	|	3year	|	[Dividend/FCF]  cagr  3year	|
|	26	|	cagr	|	1year	|	[Dividend/FCF]  cagr  1year	|
|	260	|	latest	|	last	|	[Didner & Gerge Smallcap]  holdings	|
|	261	|	latest	|	last	|	[Didner & Gerge Smallcap]  change	|
|	262	|	latest	|	last	|	[Didner & Gerge Microcap]  holdings	|
|	263	|	latest	|	last	|	[Didner & Gerge Microcap]  change	|
|	264	|	latest	|	last	|	[Spiltan Sweden] holdings	|
|	265	|	latest	|	last	|	[Spiltan Sweden]  change	|
|	266	|	latest	|	last	|	[Spiltan Dalarna] holdings	|
|	267	|	latest	|	last	|	[Spiltan Dalarna]  change	|
|	268	|	latest	|	last	|	[Spiltan Smaland] holdings	|
|	269	|	latest	|	last	|	[Spiltan Smaland]  change	|
|	27	|	high	|	15year	|	[Earnings/FCF]  high  15year	|
|	27	|	high	|	5year	|	[Earnings/FCF]  high  5year	|
|	27	|	high	|	7year	|	[Earnings/FCF]  high  7year	|
|	27	|	high	|	10year	|	[Earnings/FCF]  high  10year	|
|	27	|	high	|	3year	|	[Earnings/FCF]  high  3year	|
|	27	|	high	|	1year	|	[Earnings/FCF]  high  1year	|
|	27	|	latest	|	last	|	[Earnings/FCF]  latest	|
|	27	|	low	|	15year	|	[Earnings/FCF]  low  15year	|
|	27	|	low	|	5year	|	[Earnings/FCF]  low  5year	|
|	27	|	low	|	7year	|	[Earnings/FCF]  low  7year	|
|	27	|	low	|	10year	|	[Earnings/FCF]  low  10year	|
|	27	|	low	|	3year	|	[Earnings/FCF]  low  3year	|
|	27	|	low	|	1year	|	[Earnings/FCF]  low  1year	|
|	27	|	mean	|	15year	|	[Earnings/FCF]  mean  15year	|
|	27	|	mean	|	5year	|	[Earnings/FCF]  mean  5year	|
|	27	|	mean	|	7year	|	[Earnings/FCF]  mean  7year	|
|	27	|	mean	|	10year	|	[Earnings/FCF]  mean  10year	|
|	27	|	mean	|	3year	|	[Earnings/FCF]  mean  3year	|
|	27	|	mean	|	1year	|	[Earnings/FCF]  mean  1year	|
|	27	|	cagr	|	15year	|	[Earnings/FCF]  cagr  15year	|
|	27	|	cagr	|	5year	|	[Earnings/FCF]  cagr  5year	|
|	27	|	cagr	|	7year	|	[Earnings/FCF]  cagr  7year	|
|	27	|	cagr	|	10year	|	[Earnings/FCF]  cagr  10year	|
|	27	|	cagr	|	3year	|	[Earnings/FCF]  cagr  3year	|
|	27	|	cagr	|	1year	|	[Earnings/FCF]  cagr  1year	|
|	270	|	latest	|	last	|	[Avanza Zero]  holdings	|
|	271	|	latest	|	last	|	[Avanza Zero]  change	|
|	272	|	latest	|	last	|	[Nordnet Superfond]  holdings	|
|	273	|	latest	|	last	|	[Nordnet Superfond]  change	|
|	274	|	latest	|	last	|	[Investmentcompany]  net assets value	|
|	275	|	latest	|	last	|	[Investmentcompany]  discount	|
|	276	|	latest	|	last	|	[Investmentcompany]  discount change 3 month	|
|	277	|	latest	|	last	|	[Real Estate] net assets value	|
|	278	|	latest	|	last	|	[Real Estate] interest coverage ratio	|
|	279	|	latest	|	last	|	[Real Estate]  loan-to-value-ratio	|
|	28	|	high	|	15year	|	[Gross margin]  high  15year	|
|	28	|	high	|	5year	|	[Gross margin]  high  5year	|
|	28	|	high	|	7year	|	[Gross margin]  high  7year	|
|	28	|	high	|	10year	|	[Gross margin]  high  10year	|
|	28	|	high	|	3year	|	[Gross margin]  high  3year	|
|	28	|	high	|	1year	|	[Gross margin]  high  1year	|
|	28	|	latest	|	last	|	[Gross margin]  latest	|
|	28	|	low	|	15year	|	[Gross margin]  low  15year	|
|	28	|	low	|	5year	|	[Gross margin]  low  5year	|
|	28	|	low	|	7year	|	[Gross margin]  low  7year	|
|	28	|	low	|	10year	|	[Gross margin]  low  10year	|
|	28	|	low	|	3year	|	[Gross margin]  low  3year	|
|	28	|	low	|	1year	|	[Gross margin]  low  1year	|
|	28	|	mean	|	15year	|	[Gross margin]  mean  15year	|
|	28	|	mean	|	5year	|	[Gross margin]  mean  5year	|
|	28	|	mean	|	7year	|	[Gross margin]  mean  7year	|
|	28	|	mean	|	10year	|	[Gross margin]  mean  10year	|
|	28	|	mean	|	3year	|	[Gross margin]  mean  3year	|
|	28	|	mean	|	1year	|	[Gross margin]  mean  1year	|
|	28	|	cagr	|	15year	|	[Gross margin]  cagr  15year	|
|	28	|	cagr	|	5year	|	[Gross margin]  cagr  5year	|
|	28	|	cagr	|	7year	|	[Gross margin]  cagr  7year	|
|	28	|	cagr	|	10year	|	[Gross margin]  cagr  10year	|
|	28	|	cagr	|	3year	|	[Gross margin]  cagr  3year	|
|	28	|	cagr	|	1year	|	[Gross margin]  cagr  1year	|
|	280	|	latest	|	last	|	[Real Estate]  occupancy rate	|
|	281	|	latest	|	last	|	[Real Estate] net operating income million	|
|	282	|	latest	|	last	|	[Real Estate] net operating income per share	|
|	283	|	latest	|	last	|	[Real Estate] net operating margin	|
|	284	|	latest	|	last	|	[Real Estate]  property profit million	|
|	285	|	latest	|	last	|	[Real Estate]  property profit per share	|
|	286	|	latest	|	last	|	[Real Estate]  property profit margin	|
|	287	|	latest	|	last	|	[Real Estate]  nav discount	|
|	288	|	latest	|	last	|	[Real Estate]  P / net operating	|
|	289	|	latest	|	last	|	[Real Estate]  P / property profit	|
|	29	|	high	|	15year	|	[Operating margin]  high  15year	|
|	29	|	high	|	5year	|	[Operating margin]  high  5year	|
|	29	|	high	|	7year	|	[Operating margin]  high  7year	|
|	29	|	high	|	10year	|	[Operating margin]  high  10year	|
|	29	|	high	|	3year	|	[Operating margin]  high  3year	|
|	29	|	high	|	1year	|	[Operating margin]  high  1year	|
|	29	|	latest	|	last	|	[Operating margin]  latest	|
|	29	|	low	|	15year	|	[Operating margin]  low  15year	|
|	29	|	low	|	5year	|	[Operating margin]  low  5year	|
|	29	|	low	|	7year	|	[Operating margin]  low  7year	|
|	29	|	low	|	10year	|	[Operating margin]  low  10year	|
|	29	|	low	|	3year	|	[Operating margin]  low  3year	|
|	29	|	low	|	1year	|	[Operating margin]  low  1year	|
|	29	|	mean	|	15year	|	[Operating margin]  mean  15year	|
|	29	|	mean	|	5year	|	[Operating margin]  mean  5year	|
|	29	|	mean	|	7year	|	[Operating margin]  mean  7year	|
|	29	|	mean	|	10year	|	[Operating margin]  mean  10year	|
|	29	|	mean	|	3year	|	[Operating margin]  mean  3year	|
|	29	|	mean	|	1year	|	[Operating margin]  mean  1year	|
|	29	|	cagr	|	15year	|	[Operating margin]  cagr  15year	|
|	29	|	cagr	|	5year	|	[Operating margin]  cagr  5year	|
|	29	|	cagr	|	7year	|	[Operating margin]  cagr  7year	|
|	29	|	cagr	|	10year	|	[Operating margin]  cagr  10year	|
|	29	|	cagr	|	3year	|	[Operating margin]  cagr  3year	|
|	29	|	cagr	|	1year	|	[Operating margin]  cagr  1year	|
|	290	|	latest	|	last	|	[Banks]  C/I-Ratio	|
|	291	|	latest	|	last	|	[Banks]  Credit losses	|
|	292	|	latest	|	last	|	[Banks]  Common Equity Tier 1	|
|	293	|	latest	|	last	|	[Banks]  Tier 1 capital	|
|	294	|	latest	|	last	|	[Banks]  Capital adequacy	|
|	295	|	latest	|	last	|	[Banks]  Deposits / Lendings	|
|	296	|	latest	|	last	|	[Banks]  Liquidity Coverage Ratio (LCR)	|
|	3	|	high	|	15year	|	[P/S]  high  15year	|
|	3	|	high	|	5year	|	[P/S]  high  5year	|
|	3	|	high	|	7year	|	[P/S]  high  7year	|
|	3	|	high	|	10year	|	[P/S]  high  10year	|
|	3	|	high	|	3year	|	[P/S]  high  3year	|
|	3	|	high	|	1year	|	[P/S]  high  1year	|
|	3	|	latest	|	last	|	[P/S]  latest	|
|	3	|	low	|	15year	|	[P/S]  low  15year	|
|	3	|	low	|	5year	|	[P/S]  low  5year	|
|	3	|	low	|	7year	|	[P/S]  low  7year	|
|	3	|	low	|	10year	|	[P/S]  low  10year	|
|	3	|	low	|	3year	|	[P/S]  low  3year	|
|	3	|	low	|	1year	|	[P/S]  low  1year	|
|	3	|	mean	|	15year	|	[P/S]  mean  15year	|
|	3	|	mean	|	5year	|	[P/S]  mean  5year	|
|	3	|	mean	|	7year	|	[P/S]  mean  7year	|
|	3	|	mean	|	10year	|	[P/S]  mean  10year	|
|	3	|	mean	|	3year	|	[P/S]  mean  3year	|
|	3	|	mean	|	1year	|	[P/S]  mean  1year	|
|	3	|	cagr	|	15year	|	[P/S]  cagr  15year	|
|	3	|	cagr	|	5year	|	[P/S]  cagr  5year	|
|	3	|	cagr	|	7year	|	[P/S]  cagr  7year	|
|	3	|	cagr	|	10year	|	[P/S]  cagr  10year	|
|	3	|	cagr	|	3year	|	[P/S]  cagr  3year	|
|	3	|	cagr	|	1year	|	[P/S]  cagr  1year	|
|	30	|	high	|	15year	|	[Profit margin]  high  15year	|
|	30	|	high	|	5year	|	[Profit margin]  high  5year	|
|	30	|	high	|	7year	|	[Profit margin]  high  7year	|
|	30	|	high	|	10year	|	[Profit margin]  high  10year	|
|	30	|	high	|	3year	|	[Profit margin]  high  3year	|
|	30	|	high	|	1year	|	[Profit margin]  high  1year	|
|	30	|	latest	|	last	|	[Profit margin]  latest	|
|	30	|	low	|	15year	|	[Profit margin]  low  15year	|
|	30	|	low	|	5year	|	[Profit margin]  low  5year	|
|	30	|	low	|	7year	|	[Profit margin]  low  7year	|
|	30	|	low	|	10year	|	[Profit margin]  low  10year	|
|	30	|	low	|	3year	|	[Profit margin]  low  3year	|
|	30	|	low	|	1year	|	[Profit margin]  low  1year	|
|	30	|	mean	|	15year	|	[Profit margin]  mean  15year	|
|	30	|	mean	|	5year	|	[Profit margin]  mean  5year	|
|	30	|	mean	|	7year	|	[Profit margin]  mean  7year	|
|	30	|	mean	|	10year	|	[Profit margin]  mean  10year	|
|	30	|	mean	|	3year	|	[Profit margin]  mean  3year	|
|	30	|	mean	|	1year	|	[Profit margin]  mean  1year	|
|	30	|	cagr	|	15year	|	[Profit margin]  cagr  15year	|
|	30	|	cagr	|	5year	|	[Profit margin]  cagr  5year	|
|	30	|	cagr	|	7year	|	[Profit margin]  cagr  7year	|
|	30	|	cagr	|	10year	|	[Profit margin]  cagr  10year	|
|	30	|	cagr	|	3year	|	[Profit margin]  cagr  3year	|
|	30	|	cagr	|	1year	|	[Profit margin]  cagr  1year	|
|	31	|	high	|	15year	|	[FCF margin]  high  15year	|
|	31	|	high	|	5year	|	[FCF margin]  high  5year	|
|	31	|	high	|	7year	|	[FCF margin]  high  7year	|
|	31	|	high	|	10year	|	[FCF margin]  high  10year	|
|	31	|	high	|	3year	|	[FCF margin]  high  3year	|
|	31	|	high	|	1year	|	[FCF margin]  high  1year	|
|	31	|	latest	|	last	|	[FCF margin]  latest	|
|	31	|	low	|	15year	|	[FCF margin]  low  15year	|
|	31	|	low	|	5year	|	[FCF margin]  low  5year	|
|	31	|	low	|	7year	|	[FCF margin]  low  7year	|
|	31	|	low	|	10year	|	[FCF margin]  low  10year	|
|	31	|	low	|	3year	|	[FCF margin]  low  3year	|
|	31	|	low	|	1year	|	[FCF margin]  low  1year	|
|	31	|	mean	|	15year	|	[FCF margin]  mean  15year	|
|	31	|	mean	|	5year	|	[FCF margin]  mean  5year	|
|	31	|	mean	|	7year	|	[FCF margin]  mean  7year	|
|	31	|	mean	|	10year	|	[FCF margin]  mean  10year	|
|	31	|	mean	|	3year	|	[FCF margin]  mean  3year	|
|	31	|	mean	|	1year	|	[FCF margin]  mean  1year	|
|	31	|	cagr	|	15year	|	[FCF margin]  cagr  15year	|
|	31	|	cagr	|	5year	|	[FCF margin]  cagr  5year	|
|	31	|	cagr	|	7year	|	[FCF margin]  cagr  7year	|
|	31	|	cagr	|	10year	|	[FCF margin]  cagr  10year	|
|	31	|	cagr	|	3year	|	[FCF margin]  cagr  3year	|
|	31	|	cagr	|	1year	|	[FCF margin]  cagr  1year	|
|	32	|	high	|	15year	|	[EBITDA margin]  high  15year	|
|	32	|	high	|	5year	|	[EBITDA margin]  high  5year	|
|	32	|	high	|	7year	|	[EBITDA margin]  high  7year	|
|	32	|	high	|	10year	|	[EBITDA margin]  high  10year	|
|	32	|	high	|	3year	|	[EBITDA margin]  high  3year	|
|	32	|	high	|	1year	|	[EBITDA margin]  high  1year	|
|	32	|	latest	|	last	|	[EBITDA margin]  latest	|
|	32	|	low	|	15year	|	[EBITDA margin]  low  15year	|
|	32	|	low	|	5year	|	[EBITDA margin]  low  5year	|
|	32	|	low	|	7year	|	[EBITDA margin]  low  7year	|
|	32	|	low	|	10year	|	[EBITDA margin]  low  10year	|
|	32	|	low	|	3year	|	[EBITDA margin]  low  3year	|
|	32	|	low	|	1year	|	[EBITDA margin]  low  1year	|
|	32	|	mean	|	15year	|	[EBITDA margin]  mean  15year	|
|	32	|	mean	|	5year	|	[EBITDA margin]  mean  5year	|
|	32	|	mean	|	7year	|	[EBITDA margin]  mean  7year	|
|	32	|	mean	|	10year	|	[EBITDA margin]  mean  10year	|
|	32	|	mean	|	3year	|	[EBITDA margin]  mean  3year	|
|	32	|	mean	|	1year	|	[EBITDA margin]  mean  1year	|
|	32	|	cagr	|	15year	|	[EBITDA margin]  cagr  15year	|
|	32	|	cagr	|	5year	|	[EBITDA margin]  cagr  5year	|
|	32	|	cagr	|	7year	|	[EBITDA margin]  cagr  7year	|
|	32	|	cagr	|	10year	|	[EBITDA margin]  cagr  10year	|
|	32	|	cagr	|	3year	|	[EBITDA margin]  cagr  3year	|
|	32	|	cagr	|	1year	|	[EBITDA margin]  cagr  1year	|
|	33	|	high	|	15year	|	[Return on Equity ]  high  15year	|
|	33	|	high	|	5year	|	[Return on Equity ]  high  5year	|
|	33	|	high	|	7year	|	[Return on Equity ]  high  7year	|
|	33	|	high	|	10year	|	[Return on Equity ]  high  10year	|
|	33	|	high	|	3year	|	[Return on Equity ]  high  3year	|
|	33	|	high	|	1year	|	[Return on Equity ]  high  1year	|
|	33	|	latest	|	last	|	[Return on Equity ]  latest	|
|	33	|	low	|	15year	|	[Return on Equity ]  low  15year	|
|	33	|	low	|	5year	|	[Return on Equity ]  low  5year	|
|	33	|	low	|	7year	|	[Return on Equity ]  low  7year	|
|	33	|	low	|	10year	|	[Return on Equity ]  low  10year	|
|	33	|	low	|	3year	|	[Return on Equity ]  low  3year	|
|	33	|	low	|	1year	|	[Return on Equity ]  low  1year	|
|	33	|	mean	|	15year	|	[Return on Equity ]  mean  15year	|
|	33	|	mean	|	5year	|	[Return on Equity ]  mean  5year	|
|	33	|	mean	|	7year	|	[Return on Equity ]  mean  7year	|
|	33	|	mean	|	10year	|	[Return on Equity ]  mean  10year	|
|	33	|	mean	|	3year	|	[Return on Equity ]  mean  3year	|
|	33	|	mean	|	1year	|	[Return on Equity ]  mean  1year	|
|	33	|	cagr	|	15year	|	[Return on Equity ]  cagr  15year	|
|	33	|	cagr	|	5year	|	[Return on Equity ]  cagr  5year	|
|	33	|	cagr	|	7year	|	[Return on Equity ]  cagr  7year	|
|	33	|	cagr	|	10year	|	[Return on Equity ]  cagr  10year	|
|	33	|	cagr	|	3year	|	[Return on Equity ]  cagr  3year	|
|	33	|	cagr	|	1year	|	[Return on Equity ]  cagr  1year	|
|	34	|	high	|	15year	|	[Return on Assets]  high  15year	|
|	34	|	high	|	5year	|	[Return on Assets]  high  5year	|
|	34	|	high	|	7year	|	[Return on Assets]  high  7year	|
|	34	|	high	|	10year	|	[Return on Assets]  high  10year	|
|	34	|	high	|	3year	|	[Return on Assets]  high  3year	|
|	34	|	high	|	1year	|	[Return on Assets]  high  1year	|
|	34	|	latest	|	last	|	[Return on Assets]  latest	|
|	34	|	low	|	15year	|	[Return on Assets]  low  15year	|
|	34	|	low	|	5year	|	[Return on Assets]  low  5year	|
|	34	|	low	|	7year	|	[Return on Assets]  low  7year	|
|	34	|	low	|	10year	|	[Return on Assets]  low  10year	|
|	34	|	low	|	3year	|	[Return on Assets]  low  3year	|
|	34	|	low	|	1year	|	[Return on Assets]  low  1year	|
|	34	|	mean	|	15year	|	[Return on Assets]  mean  15year	|
|	34	|	mean	|	5year	|	[Return on Assets]  mean  5year	|
|	34	|	mean	|	7year	|	[Return on Assets]  mean  7year	|
|	34	|	mean	|	10year	|	[Return on Assets]  mean  10year	|
|	34	|	mean	|	3year	|	[Return on Assets]  mean  3year	|
|	34	|	mean	|	1year	|	[Return on Assets]  mean  1year	|
|	34	|	cagr	|	15year	|	[Return on Assets]  cagr  15year	|
|	34	|	cagr	|	5year	|	[Return on Assets]  cagr  5year	|
|	34	|	cagr	|	7year	|	[Return on Assets]  cagr  7year	|
|	34	|	cagr	|	10year	|	[Return on Assets]  cagr  10year	|
|	34	|	cagr	|	3year	|	[Return on Assets]  cagr  3year	|
|	34	|	cagr	|	1year	|	[Return on Assets]  cagr  1year	|
|	35	|	high	|	15year	|	[Return on tangible assets ]  high  15year	|
|	35	|	high	|	5year	|	[Return on tangible assets ]  high  5year	|
|	35	|	high	|	7year	|	[Return on tangible assets ]  high  7year	|
|	35	|	high	|	10year	|	[Return on tangible assets ]  high  10year	|
|	35	|	high	|	3year	|	[Return on tangible assets ]  high  3year	|
|	35	|	high	|	1year	|	[Return on tangible assets ]  high  1year	|
|	35	|	latest	|	last	|	[Return on tangible assets ]  latest	|
|	35	|	low	|	15year	|	[Return on tangible assets ]  low  15year	|
|	35	|	low	|	5year	|	[Return on tangible assets ]  low  5year	|
|	35	|	low	|	7year	|	[Return on tangible assets ]  low  7year	|
|	35	|	low	|	10year	|	[Return on tangible assets ]  low  10year	|
|	35	|	low	|	3year	|	[Return on tangible assets ]  low  3year	|
|	35	|	low	|	1year	|	[Return on tangible assets ]  low  1year	|
|	35	|	mean	|	15year	|	[Return on tangible assets ]  mean  15year	|
|	35	|	mean	|	5year	|	[Return on tangible assets ]  mean  5year	|
|	35	|	mean	|	7year	|	[Return on tangible assets ]  mean  7year	|
|	35	|	mean	|	10year	|	[Return on tangible assets ]  mean  10year	|
|	35	|	mean	|	3year	|	[Return on tangible assets ]  mean  3year	|
|	35	|	mean	|	1year	|	[Return on tangible assets ]  mean  1year	|
|	35	|	cagr	|	15year	|	[Return on tangible assets ]  cagr  15year	|
|	35	|	cagr	|	5year	|	[Return on tangible assets ]  cagr  5year	|
|	35	|	cagr	|	7year	|	[Return on tangible assets ]  cagr  7year	|
|	35	|	cagr	|	10year	|	[Return on tangible assets ]  cagr  10year	|
|	35	|	cagr	|	3year	|	[Return on tangible assets ]  cagr  3year	|
|	35	|	cagr	|	1year	|	[Return on tangible assets ]  cagr  1year	|
|	36	|	high	|	15year	|	[Return on Capital]  high  15year	|
|	36	|	high	|	5year	|	[Return on Capital]  high  5year	|
|	36	|	high	|	7year	|	[Return on Capital]  high  7year	|
|	36	|	high	|	10year	|	[Return on Capital]  high  10year	|
|	36	|	high	|	3year	|	[Return on Capital]  high  3year	|
|	36	|	high	|	1year	|	[Return on Capital]  high  1year	|
|	36	|	latest	|	last	|	[Return on Capital]  latest	|
|	36	|	low	|	15year	|	[Return on Capital]  low  15year	|
|	36	|	low	|	5year	|	[Return on Capital]  low  5year	|
|	36	|	low	|	7year	|	[Return on Capital]  low  7year	|
|	36	|	low	|	10year	|	[Return on Capital]  low  10year	|
|	36	|	low	|	3year	|	[Return on Capital]  low  3year	|
|	36	|	low	|	1year	|	[Return on Capital]  low  1year	|
|	36	|	mean	|	15year	|	[Return on Capital]  mean  15year	|
|	36	|	mean	|	5year	|	[Return on Capital]  mean  5year	|
|	36	|	mean	|	7year	|	[Return on Capital]  mean  7year	|
|	36	|	mean	|	10year	|	[Return on Capital]  mean  10year	|
|	36	|	mean	|	3year	|	[Return on Capital]  mean  3year	|
|	36	|	mean	|	1year	|	[Return on Capital]  mean  1year	|
|	36	|	cagr	|	15year	|	[Return on Capital]  cagr  15year	|
|	36	|	cagr	|	5year	|	[Return on Capital]  cagr  5year	|
|	36	|	cagr	|	7year	|	[Return on Capital]  cagr  7year	|
|	36	|	cagr	|	10year	|	[Return on Capital]  cagr  10year	|
|	36	|	cagr	|	3year	|	[Return on Capital]  cagr  3year	|
|	36	|	cagr	|	1year	|	[Return on Capital]  cagr  1year	|
|	37	|	high	|	15year	|	[Return on Invested capital]  high  15year	|
|	37	|	high	|	5year	|	[Return on Invested capital]  high  5year	|
|	37	|	high	|	7year	|	[Return on Invested capital]  high  7year	|
|	37	|	high	|	10year	|	[Return on Invested capital]  high  10year	|
|	37	|	high	|	3year	|	[Return on Invested capital]  high  3year	|
|	37	|	high	|	1year	|	[Return on Invested capital]  high  1year	|
|	37	|	latest	|	last	|	[Return on Invested capital]  latest	|
|	37	|	low	|	15year	|	[Return on Invested capital]  low  15year	|
|	37	|	low	|	5year	|	[Return on Invested capital]  low  5year	|
|	37	|	low	|	7year	|	[Return on Invested capital]  low  7year	|
|	37	|	low	|	10year	|	[Return on Invested capital]  low  10year	|
|	37	|	low	|	3year	|	[Return on Invested capital]  low  3year	|
|	37	|	low	|	1year	|	[Return on Invested capital]  low  1year	|
|	37	|	mean	|	15year	|	[Return on Invested capital]  mean  15year	|
|	37	|	mean	|	5year	|	[Return on Invested capital]  mean  5year	|
|	37	|	mean	|	7year	|	[Return on Invested capital]  mean  7year	|
|	37	|	mean	|	10year	|	[Return on Invested capital]  mean  10year	|
|	37	|	mean	|	3year	|	[Return on Invested capital]  mean  3year	|
|	37	|	mean	|	1year	|	[Return on Invested capital]  mean  1year	|
|	37	|	cagr	|	15year	|	[Return on Invested capital]  cagr  15year	|
|	37	|	cagr	|	5year	|	[Return on Invested capital]  cagr  5year	|
|	37	|	cagr	|	7year	|	[Return on Invested capital]  cagr  7year	|
|	37	|	cagr	|	10year	|	[Return on Invested capital]  cagr  10year	|
|	37	|	cagr	|	3year	|	[Return on Invested capital]  cagr  3year	|
|	37	|	cagr	|	1year	|	[Return on Invested capital]  cagr  1year	|
|	38	|	high	|	15year	|	[Assets Turnover]  high  15year	|
|	38	|	high	|	5year	|	[Assets Turnover]  high  5year	|
|	38	|	high	|	7year	|	[Assets Turnover]  high  7year	|
|	38	|	high	|	10year	|	[Assets Turnover]  high  10year	|
|	38	|	high	|	3year	|	[Assets Turnover]  high  3year	|
|	38	|	high	|	1year	|	[Assets Turnover]  high  1year	|
|	38	|	latest	|	last	|	[Assets Turnover]  latest	|
|	38	|	low	|	15year	|	[Assets Turnover]  low  15year	|
|	38	|	low	|	5year	|	[Assets Turnover]  low  5year	|
|	38	|	low	|	7year	|	[Assets Turnover]  low  7year	|
|	38	|	low	|	10year	|	[Assets Turnover]  low  10year	|
|	38	|	low	|	3year	|	[Assets Turnover]  low  3year	|
|	38	|	low	|	1year	|	[Assets Turnover]  low  1year	|
|	38	|	mean	|	15year	|	[Assets Turnover]  mean  15year	|
|	38	|	mean	|	5year	|	[Assets Turnover]  mean  5year	|
|	38	|	mean	|	7year	|	[Assets Turnover]  mean  7year	|
|	38	|	mean	|	10year	|	[Assets Turnover]  mean  10year	|
|	38	|	mean	|	3year	|	[Assets Turnover]  mean  3year	|
|	38	|	mean	|	1year	|	[Assets Turnover]  mean  1year	|
|	38	|	cagr	|	15year	|	[Assets Turnover]  cagr  15year	|
|	38	|	cagr	|	5year	|	[Assets Turnover]  cagr  5year	|
|	38	|	cagr	|	7year	|	[Assets Turnover]  cagr  7year	|
|	38	|	cagr	|	10year	|	[Assets Turnover]  cagr  10year	|
|	38	|	cagr	|	3year	|	[Assets Turnover]  cagr  3year	|
|	38	|	cagr	|	1year	|	[Assets Turnover]  cagr  1year	|
|	39	|	high	|	15year	|	[Equity ratio]  high  15year	|
|	39	|	high	|	5year	|	[Equity ratio]  high  5year	|
|	39	|	high	|	7year	|	[Equity ratio]  high  7year	|
|	39	|	high	|	10year	|	[Equity ratio]  high  10year	|
|	39	|	high	|	3year	|	[Equity ratio]  high  3year	|
|	39	|	high	|	1year	|	[Equity ratio]  high  1year	|
|	39	|	latest	|	last	|	[Equity ratio]  latest	|
|	39	|	low	|	15year	|	[Equity ratio]  low  15year	|
|	39	|	low	|	5year	|	[Equity ratio]  low  5year	|
|	39	|	low	|	7year	|	[Equity ratio]  low  7year	|
|	39	|	low	|	10year	|	[Equity ratio]  low  10year	|
|	39	|	low	|	3year	|	[Equity ratio]  low  3year	|
|	39	|	low	|	1year	|	[Equity ratio]  low  1year	|
|	39	|	mean	|	15year	|	[Equity ratio]  mean  15year	|
|	39	|	mean	|	5year	|	[Equity ratio]  mean  5year	|
|	39	|	mean	|	7year	|	[Equity ratio]  mean  7year	|
|	39	|	mean	|	10year	|	[Equity ratio]  mean  10year	|
|	39	|	mean	|	3year	|	[Equity ratio]  mean  3year	|
|	39	|	mean	|	1year	|	[Equity ratio]  mean  1year	|
|	39	|	cagr	|	15year	|	[Equity ratio]  cagr  15year	|
|	39	|	cagr	|	5year	|	[Equity ratio]  cagr  5year	|
|	39	|	cagr	|	7year	|	[Equity ratio]  cagr  7year	|
|	39	|	cagr	|	10year	|	[Equity ratio]  cagr  10year	|
|	39	|	cagr	|	3year	|	[Equity ratio]  cagr  3year	|
|	39	|	cagr	|	1year	|	[Equity ratio]  cagr  1year	|
|	4	|	high	|	15year	|	[P/B]  high  15year	|
|	4	|	high	|	5year	|	[P/B]  high  5year	|
|	4	|	high	|	7year	|	[P/B]  high  7year	|
|	4	|	high	|	10year	|	[P/B]  high  10year	|
|	4	|	high	|	3year	|	[P/B]  high  3year	|
|	4	|	high	|	1year	|	[P/B]  high  1year	|
|	4	|	latest	|	last	|	[P/B]  latest	|
|	4	|	low	|	15year	|	[P/B]  low  15year	|
|	4	|	low	|	5year	|	[P/B]  low  5year	|
|	4	|	low	|	7year	|	[P/B]  low  7year	|
|	4	|	low	|	10year	|	[P/B]  low  10year	|
|	4	|	low	|	3year	|	[P/B]  low  3year	|
|	4	|	low	|	1year	|	[P/B]  low  1year	|
|	4	|	mean	|	15year	|	[P/B]  mean  15year	|
|	4	|	mean	|	5year	|	[P/B]  mean  5year	|
|	4	|	mean	|	7year	|	[P/B]  mean  7year	|
|	4	|	mean	|	10year	|	[P/B]  mean  10year	|
|	4	|	mean	|	3year	|	[P/B]  mean  3year	|
|	4	|	mean	|	1year	|	[P/B]  mean  1year	|
|	4	|	cagr	|	15year	|	[P/B]  cagr  15year	|
|	4	|	cagr	|	5year	|	[P/B]  cagr  5year	|
|	4	|	cagr	|	7year	|	[P/B]  cagr  7year	|
|	4	|	cagr	|	10year	|	[P/B]  cagr  10year	|
|	4	|	cagr	|	3year	|	[P/B]  cagr  3year	|
|	4	|	cagr	|	1year	|	[P/B]  cagr  1year	|
|	40	|	high	|	15year	|	[Debt to Equity]  high  15year	|
|	40	|	high	|	5year	|	[Debt to Equity]  high  5year	|
|	40	|	high	|	7year	|	[Debt to Equity]  high  7year	|
|	40	|	high	|	10year	|	[Debt to Equity]  high  10year	|
|	40	|	high	|	3year	|	[Debt to Equity]  high  3year	|
|	40	|	high	|	1year	|	[Debt to Equity]  high  1year	|
|	40	|	latest	|	last	|	[Debt to Equity]  latest	|
|	40	|	low	|	15year	|	[Debt to Equity]  low  15year	|
|	40	|	low	|	5year	|	[Debt to Equity]  low  5year	|
|	40	|	low	|	7year	|	[Debt to Equity]  low  7year	|
|	40	|	low	|	10year	|	[Debt to Equity]  low  10year	|
|	40	|	low	|	3year	|	[Debt to Equity]  low  3year	|
|	40	|	low	|	1year	|	[Debt to Equity]  low  1year	|
|	40	|	mean	|	15year	|	[Debt to Equity]  mean  15year	|
|	40	|	mean	|	5year	|	[Debt to Equity]  mean  5year	|
|	40	|	mean	|	7year	|	[Debt to Equity]  mean  7year	|
|	40	|	mean	|	10year	|	[Debt to Equity]  mean  10year	|
|	40	|	mean	|	3year	|	[Debt to Equity]  mean  3year	|
|	40	|	mean	|	1year	|	[Debt to Equity]  mean  1year	|
|	40	|	cagr	|	15year	|	[Debt to Equity]  cagr  15year	|
|	40	|	cagr	|	5year	|	[Debt to Equity]  cagr  5year	|
|	40	|	cagr	|	7year	|	[Debt to Equity]  cagr  7year	|
|	40	|	cagr	|	10year	|	[Debt to Equity]  cagr  10year	|
|	40	|	cagr	|	3year	|	[Debt to Equity]  cagr  3year	|
|	40	|	cagr	|	1year	|	[Debt to Equity]  cagr  1year	|
|	41	|	high	|	15year	|	[Net Debt]  high  15year	|
|	41	|	high	|	5year	|	[Net Debt]  high  5year	|
|	41	|	high	|	7year	|	[Net Debt]  high  7year	|
|	41	|	high	|	10year	|	[Net Debt]  high  10year	|
|	41	|	high	|	3year	|	[Net Debt]  high  3year	|
|	41	|	high	|	1year	|	[Net Debt]  high  1year	|
|	41	|	latest	|	last	|	[Net Debt]  latest	|
|	41	|	low	|	15year	|	[Net Debt]  low  15year	|
|	41	|	low	|	5year	|	[Net Debt]  low  5year	|
|	41	|	low	|	7year	|	[Net Debt]  low  7year	|
|	41	|	low	|	10year	|	[Net Debt]  low  10year	|
|	41	|	low	|	3year	|	[Net Debt]  low  3year	|
|	41	|	low	|	1year	|	[Net Debt]  low  1year	|
|	41	|	mean	|	15year	|	[Net Debt]  mean  15year	|
|	41	|	mean	|	5year	|	[Net Debt]  mean  5year	|
|	41	|	mean	|	7year	|	[Net Debt]  mean  7year	|
|	41	|	mean	|	10year	|	[Net Debt]  mean  10year	|
|	41	|	mean	|	3year	|	[Net Debt]  mean  3year	|
|	41	|	mean	|	1year	|	[Net Debt]  mean  1year	|
|	41	|	cagr	|	15year	|	[Net Debt]  cagr  15year	|
|	41	|	cagr	|	5year	|	[Net Debt]  cagr  5year	|
|	41	|	cagr	|	7year	|	[Net Debt]  cagr  7year	|
|	41	|	cagr	|	10year	|	[Net Debt]  cagr  10year	|
|	41	|	cagr	|	3year	|	[Net Debt]  cagr  3year	|
|	41	|	cagr	|	1year	|	[Net Debt]  cagr  1year	|
|	42	|	high	|	15year	|	[Net Debt / EBITDA]  high  15year	|
|	42	|	high	|	5year	|	[Net Debt / EBITDA]  high  5year	|
|	42	|	high	|	7year	|	[Net Debt / EBITDA]  high  7year	|
|	42	|	high	|	10year	|	[Net Debt / EBITDA]  high  10year	|
|	42	|	high	|	3year	|	[Net Debt / EBITDA]  high  3year	|
|	42	|	high	|	1year	|	[Net Debt / EBITDA]  high  1year	|
|	42	|	latest	|	last	|	[Net Debt / EBITDA]  latest	|
|	42	|	low	|	15year	|	[Net Debt / EBITDA]  low  15year	|
|	42	|	low	|	5year	|	[Net Debt / EBITDA]  low  5year	|
|	42	|	low	|	7year	|	[Net Debt / EBITDA]  low  7year	|
|	42	|	low	|	10year	|	[Net Debt / EBITDA]  low  10year	|
|	42	|	low	|	3year	|	[Net Debt / EBITDA]  low  3year	|
|	42	|	low	|	1year	|	[Net Debt / EBITDA]  low  1year	|
|	42	|	mean	|	15year	|	[Net Debt / EBITDA]  mean  15year	|
|	42	|	mean	|	5year	|	[Net Debt / EBITDA]  mean  5year	|
|	42	|	mean	|	7year	|	[Net Debt / EBITDA]  mean  7year	|
|	42	|	mean	|	10year	|	[Net Debt / EBITDA]  mean  10year	|
|	42	|	mean	|	3year	|	[Net Debt / EBITDA]  mean  3year	|
|	42	|	mean	|	1year	|	[Net Debt / EBITDA]  mean  1year	|
|	42	|	cagr	|	15year	|	[Net Debt / EBITDA]  cagr  15year	|
|	42	|	cagr	|	5year	|	[Net Debt / EBITDA]  cagr  5year	|
|	42	|	cagr	|	7year	|	[Net Debt / EBITDA]  cagr  7year	|
|	42	|	cagr	|	10year	|	[Net Debt / EBITDA]  cagr  10year	|
|	42	|	cagr	|	3year	|	[Net Debt / EBITDA]  cagr  3year	|
|	42	|	cagr	|	1year	|	[Net Debt / EBITDA]  cagr  1year	|
|	44	|	high	|	15year	|	[Current ratio]  high  15year	|
|	44	|	high	|	5year	|	[Current ratio]  high  5year	|
|	44	|	high	|	7year	|	[Current ratio]  high  7year	|
|	44	|	high	|	10year	|	[Current ratio]  high  10year	|
|	44	|	high	|	3year	|	[Current ratio]  high  3year	|
|	44	|	high	|	1year	|	[Current ratio]  high  1year	|
|	44	|	latest	|	last	|	[Current ratio]  latest	|
|	44	|	low	|	15year	|	[Current ratio]  low  15year	|
|	44	|	low	|	5year	|	[Current ratio]  low  5year	|
|	44	|	low	|	7year	|	[Current ratio]  low  7year	|
|	44	|	low	|	10year	|	[Current ratio]  low  10year	|
|	44	|	low	|	3year	|	[Current ratio]  low  3year	|
|	44	|	low	|	1year	|	[Current ratio]  low  1year	|
|	44	|	mean	|	15year	|	[Current ratio]  mean  15year	|
|	44	|	mean	|	5year	|	[Current ratio]  mean  5year	|
|	44	|	mean	|	7year	|	[Current ratio]  mean  7year	|
|	44	|	mean	|	10year	|	[Current ratio]  mean  10year	|
|	44	|	mean	|	3year	|	[Current ratio]  mean  3year	|
|	44	|	mean	|	1year	|	[Current ratio]  mean  1year	|
|	44	|	cagr	|	15year	|	[Current ratio]  cagr  15year	|
|	44	|	cagr	|	5year	|	[Current ratio]  cagr  5year	|
|	44	|	cagr	|	7year	|	[Current ratio]  cagr  7year	|
|	44	|	cagr	|	10year	|	[Current ratio]  cagr  10year	|
|	44	|	cagr	|	3year	|	[Current ratio]  cagr  3year	|
|	44	|	cagr	|	1year	|	[Current ratio]  cagr  1year	|
|	45	|	high	|	15year	|	[W.Cap/N.C.liab.]  high  15year	|
|	45	|	high	|	5year	|	[W.Cap/N.C.liab.]  high  5year	|
|	45	|	high	|	7year	|	[W.Cap/N.C.liab.]  high  7year	|
|	45	|	high	|	10year	|	[W.Cap/N.C.liab.]  high  10year	|
|	45	|	high	|	3year	|	[W.Cap/N.C.liab.]  high  3year	|
|	45	|	high	|	1year	|	[W.Cap/N.C.liab.]  high  1year	|
|	45	|	latest	|	last	|	[W.Cap/N.C.liab.]  latest	|
|	45	|	low	|	15year	|	[W.Cap/N.C.liab.]  low  15year	|
|	45	|	low	|	5year	|	[W.Cap/N.C.liab.]  low  5year	|
|	45	|	low	|	7year	|	[W.Cap/N.C.liab.]  low  7year	|
|	45	|	low	|	10year	|	[W.Cap/N.C.liab.]  low  10year	|
|	45	|	low	|	3year	|	[W.Cap/N.C.liab.]  low  3year	|
|	45	|	low	|	1year	|	[W.Cap/N.C.liab.]  low  1year	|
|	45	|	mean	|	15year	|	[W.Cap/N.C.liab.]  mean  15year	|
|	45	|	mean	|	5year	|	[W.Cap/N.C.liab.]  mean  5year	|
|	45	|	mean	|	7year	|	[W.Cap/N.C.liab.]  mean  7year	|
|	45	|	mean	|	10year	|	[W.Cap/N.C.liab.]  mean  10year	|
|	45	|	mean	|	3year	|	[W.Cap/N.C.liab.]  mean  3year	|
|	45	|	mean	|	1year	|	[W.Cap/N.C.liab.]  mean  1year	|
|	45	|	cagr	|	15year	|	[W.Cap/N.C.liab.]  cagr  15year	|
|	45	|	cagr	|	5year	|	[W.Cap/N.C.liab.]  cagr  5year	|
|	45	|	cagr	|	7year	|	[W.Cap/N.C.liab.]  cagr  7year	|
|	45	|	cagr	|	10year	|	[W.Cap/N.C.liab.]  cagr  10year	|
|	45	|	cagr	|	3year	|	[W.Cap/N.C.liab.]  cagr  3year	|
|	45	|	cagr	|	1year	|	[W.Cap/N.C.liab.]  cagr  1year	|
|	46	|	high	|	15year	|	[Cash-%]  high  15year	|
|	46	|	high	|	5year	|	[Cash-%]  high  5year	|
|	46	|	high	|	7year	|	[Cash-%]  high  7year	|
|	46	|	high	|	10year	|	[Cash-%]  high  10year	|
|	46	|	high	|	3year	|	[Cash-%]  high  3year	|
|	46	|	high	|	1year	|	[Cash-%]  high  1year	|
|	46	|	latest	|	last	|	[Cash-%]  latest	|
|	46	|	low	|	15year	|	[Cash-%]  low  15year	|
|	46	|	low	|	5year	|	[Cash-%]  low  5year	|
|	46	|	low	|	7year	|	[Cash-%]  low  7year	|
|	46	|	low	|	10year	|	[Cash-%]  low  10year	|
|	46	|	low	|	3year	|	[Cash-%]  low  3year	|
|	46	|	low	|	1year	|	[Cash-%]  low  1year	|
|	46	|	mean	|	15year	|	[Cash-%]  mean  15year	|
|	46	|	mean	|	5year	|	[Cash-%]  mean  5year	|
|	46	|	mean	|	7year	|	[Cash-%]  mean  7year	|
|	46	|	mean	|	10year	|	[Cash-%]  mean  10year	|
|	46	|	mean	|	3year	|	[Cash-%]  mean  3year	|
|	46	|	mean	|	1year	|	[Cash-%]  mean  1year	|
|	46	|	cagr	|	15year	|	[Cash-%]  cagr  15year	|
|	46	|	cagr	|	5year	|	[Cash-%]  cagr  5year	|
|	46	|	cagr	|	7year	|	[Cash-%]  cagr  7year	|
|	46	|	cagr	|	10year	|	[Cash-%]  cagr  10year	|
|	46	|	cagr	|	3year	|	[Cash-%]  cagr  3year	|
|	46	|	cagr	|	1year	|	[Cash-%]  cagr  1year	|
|	49	|	high	|	15year	|	[Enterprise Value]  high  15year	|
|	49	|	high	|	5year	|	[Enterprise Value]  high  5year	|
|	49	|	high	|	7year	|	[Enterprise Value]  high  7year	|
|	49	|	high	|	10year	|	[Enterprise Value]  high  10year	|
|	49	|	high	|	3year	|	[Enterprise Value]  high  3year	|
|	49	|	high	|	1year	|	[Enterprise Value]  high  1year	|
|	49	|	latest	|	last	|	[Enterprise Value]  latest	|
|	49	|	low	|	15year	|	[Enterprise Value]  low  15year	|
|	49	|	low	|	5year	|	[Enterprise Value]  low  5year	|
|	49	|	low	|	7year	|	[Enterprise Value]  low  7year	|
|	49	|	low	|	10year	|	[Enterprise Value]  low  10year	|
|	49	|	low	|	3year	|	[Enterprise Value]  low  3year	|
|	49	|	low	|	1year	|	[Enterprise Value]  low  1year	|
|	49	|	mean	|	15year	|	[Enterprise Value]  mean  15year	|
|	49	|	mean	|	5year	|	[Enterprise Value]  mean  5year	|
|	49	|	mean	|	7year	|	[Enterprise Value]  mean  7year	|
|	49	|	mean	|	10year	|	[Enterprise Value]  mean  10year	|
|	49	|	mean	|	3year	|	[Enterprise Value]  mean  3year	|
|	49	|	mean	|	1year	|	[Enterprise Value]  mean  1year	|
|	49	|	cagr	|	15year	|	[Enterprise Value]  cagr  15year	|
|	49	|	cagr	|	5year	|	[Enterprise Value]  cagr  5year	|
|	49	|	cagr	|	7year	|	[Enterprise Value]  cagr  7year	|
|	49	|	cagr	|	10year	|	[Enterprise Value]  cagr  10year	|
|	49	|	cagr	|	3year	|	[Enterprise Value]  cagr  3year	|
|	49	|	cagr	|	1year	|	[Enterprise Value]  cagr  1year	|
|	5	|	high	|	15year	|	[Revenue/share]  high  15year	|
|	5	|	high	|	5year	|	[Revenue/share]  high  5year	|
|	5	|	high	|	7year	|	[Revenue/share]  high  7year	|
|	5	|	high	|	10year	|	[Revenue/share]  high  10year	|
|	5	|	high	|	3year	|	[Revenue/share]  high  3year	|
|	5	|	high	|	1year	|	[Revenue/share]  high  1year	|
|	5	|	latest	|	last	|	[Revenue/share]  latest	|
|	5	|	low	|	15year	|	[Revenue/share]  low  15year	|
|	5	|	low	|	5year	|	[Revenue/share]  low  5year	|
|	5	|	low	|	7year	|	[Revenue/share]  low  7year	|
|	5	|	low	|	10year	|	[Revenue/share]  low  10year	|
|	5	|	low	|	3year	|	[Revenue/share]  low  3year	|
|	5	|	low	|	1year	|	[Revenue/share]  low  1year	|
|	5	|	mean	|	15year	|	[Revenue/share]  mean  15year	|
|	5	|	mean	|	5year	|	[Revenue/share]  mean  5year	|
|	5	|	mean	|	7year	|	[Revenue/share]  mean  7year	|
|	5	|	mean	|	10year	|	[Revenue/share]  mean  10year	|
|	5	|	mean	|	3year	|	[Revenue/share]  mean  3year	|
|	5	|	mean	|	1year	|	[Revenue/share]  mean  1year	|
|	5	|	sum	|	15year	|	[Revenue/share]  sum  15year	|
|	5	|	sum	|	5year	|	[Revenue/share]  sum  5year	|
|	5	|	sum	|	7year	|	[Revenue/share]  sum  7year	|
|	5	|	sum	|	10year	|	[Revenue/share]  sum  10year	|
|	5	|	sum	|	3year	|	[Revenue/share]  sum  3year	|
|	5	|	sum	|	1year	|	[Revenue/share]  sum  1year	|
|	5	|	cagr	|	15year	|	[Revenue/share]  cagr  15year	|
|	5	|	cagr	|	5year	|	[Revenue/share]  cagr  5year	|
|	5	|	cagr	|	7year	|	[Revenue/share]  cagr  7year	|
|	5	|	cagr	|	10year	|	[Revenue/share]  cagr  10year	|
|	5	|	cagr	|	3year	|	[Revenue/share]  cagr  3year	|
|	5	|	cagr	|	1year	|	[Revenue/share]  cagr  1year	|
|	50	|	high	|	15year	|	[Market Cap]  high  15year	|
|	50	|	high	|	5year	|	[Market Cap]  high  5year	|
|	50	|	high	|	7year	|	[Market Cap]  high  7year	|
|	50	|	high	|	10year	|	[Market Cap]  high  10year	|
|	50	|	high	|	3year	|	[Market Cap]  high  3year	|
|	50	|	high	|	1year	|	[Market Cap]  high  1year	|
|	50	|	latest	|	last	|	[Market Cap]  latest	|
|	50	|	low	|	15year	|	[Market Cap]  low  15year	|
|	50	|	low	|	5year	|	[Market Cap]  low  5year	|
|	50	|	low	|	7year	|	[Market Cap]  low  7year	|
|	50	|	low	|	10year	|	[Market Cap]  low  10year	|
|	50	|	low	|	3year	|	[Market Cap]  low  3year	|
|	50	|	low	|	1year	|	[Market Cap]  low  1year	|
|	50	|	mean	|	15year	|	[Market Cap]  mean  15year	|
|	50	|	mean	|	5year	|	[Market Cap]  mean  5year	|
|	50	|	mean	|	7year	|	[Market Cap]  mean  7year	|
|	50	|	mean	|	10year	|	[Market Cap]  mean  10year	|
|	50	|	mean	|	3year	|	[Market Cap]  mean  3year	|
|	50	|	mean	|	1year	|	[Market Cap]  mean  1year	|
|	50	|	cagr	|	15year	|	[Market Cap]  cagr  15year	|
|	50	|	cagr	|	5year	|	[Market Cap]  cagr  5year	|
|	50	|	cagr	|	7year	|	[Market Cap]  cagr  7year	|
|	50	|	cagr	|	10year	|	[Market Cap]  cagr  10year	|
|	50	|	cagr	|	3year	|	[Market Cap]  cagr  3year	|
|	50	|	cagr	|	1year	|	[Market Cap]  cagr  1year	|
|	51	|	high	|	15year	|	[OCF margin]  high  15year	|
|	51	|	high	|	5year	|	[OCF margin]  high  5year	|
|	51	|	high	|	7year	|	[OCF margin]  high  7year	|
|	51	|	high	|	10year	|	[OCF margin]  high  10year	|
|	51	|	high	|	3year	|	[OCF margin]  high  3year	|
|	51	|	high	|	1year	|	[OCF margin]  high  1year	|
|	51	|	latest	|	last	|	[OCF margin]  latest	|
|	51	|	low	|	15year	|	[OCF margin]  low  15year	|
|	51	|	low	|	5year	|	[OCF margin]  low  5year	|
|	51	|	low	|	7year	|	[OCF margin]  low  7year	|
|	51	|	low	|	10year	|	[OCF margin]  low  10year	|
|	51	|	low	|	3year	|	[OCF margin]  low  3year	|
|	51	|	low	|	1year	|	[OCF margin]  low  1year	|
|	51	|	mean	|	15year	|	[OCF margin]  mean  15year	|
|	51	|	mean	|	5year	|	[OCF margin]  mean  5year	|
|	51	|	mean	|	7year	|	[OCF margin]  mean  7year	|
|	51	|	mean	|	10year	|	[OCF margin]  mean  10year	|
|	51	|	mean	|	3year	|	[OCF margin]  mean  3year	|
|	51	|	mean	|	1year	|	[OCF margin]  mean  1year	|
|	51	|	cagr	|	15year	|	[OCF margin]  cagr  15year	|
|	51	|	cagr	|	5year	|	[OCF margin]  cagr  5year	|
|	51	|	cagr	|	7year	|	[OCF margin]  cagr  7year	|
|	51	|	cagr	|	10year	|	[OCF margin]  cagr  10year	|
|	51	|	cagr	|	3year	|	[OCF margin]  cagr  3year	|
|	51	|	cagr	|	1year	|	[OCF margin]  cagr  1year	|
|	53	|	high	|	15year	|	[Revenue]  high  15year	|
|	53	|	high	|	5year	|	[Revenue]  high  5year	|
|	53	|	high	|	7year	|	[Revenue]  high  7year	|
|	53	|	high	|	10year	|	[Revenue]  high  10year	|
|	53	|	high	|	3year	|	[Revenue]  high  3year	|
|	53	|	high	|	1year	|	[Revenue]  high  1year	|
|	53	|	low	|	15year	|	[Revenue]  low  15year	|
|	53	|	low	|	5year	|	[Revenue]  low  5year	|
|	53	|	low	|	7year	|	[Revenue]  low  7year	|
|	53	|	low	|	10year	|	[Revenue]  low  10year	|
|	53	|	low	|	3year	|	[Revenue]  low  3year	|
|	53	|	low	|	1year	|	[Revenue]  low  1year	|
|	53	|	latest	|	last	|	[Revenue]  latest	|
|	53	|	mean	|	15year	|	[Revenue]  mean  15year	|
|	53	|	mean	|	5year	|	[Revenue]  mean  5year	|
|	53	|	mean	|	7year	|	[Revenue]  mean  7year	|
|	53	|	mean	|	10year	|	[Revenue]  mean  10year	|
|	53	|	mean	|	3year	|	[Revenue]  mean  3year	|
|	53	|	mean	|	1year	|	[Revenue]  mean  1year	|
|	53	|	sum	|	15year	|	[Revenue]  sum  15year	|
|	53	|	sum	|	5year	|	[Revenue]  sum  5year	|
|	53	|	sum	|	7year	|	[Revenue]  sum  7year	|
|	53	|	sum	|	10year	|	[Revenue]  sum  10year	|
|	53	|	sum	|	3year	|	[Revenue]  sum  3year	|
|	53	|	sum	|	1year	|	[Revenue]  sum  1year	|
|	53	|	cagr	|	15year	|	[Revenue]  cagr  15year	|
|	53	|	cagr	|	5year	|	[Revenue]  cagr  5year	|
|	53	|	cagr	|	7year	|	[Revenue]  cagr  7year	|
|	53	|	cagr	|	10year	|	[Revenue]  cagr  10year	|
|	53	|	cagr	|	3year	|	[Revenue]  cagr  3year	|
|	53	|	cagr	|	1year	|	[Revenue]  cagr  1year	|
|	53	|	psh	|	last	|	[Revenue]  psh	|
|	54	|	high	|	15year	|	[EBITDA]  high  15year	|
|	54	|	high	|	5year	|	[EBITDA]  high  5year	|
|	54	|	high	|	7year	|	[EBITDA]  high  7year	|
|	54	|	high	|	10year	|	[EBITDA]  high  10year	|
|	54	|	high	|	3year	|	[EBITDA]  high  3year	|
|	54	|	high	|	1year	|	[EBITDA]  high  1year	|
|	54	|	low	|	15year	|	[EBITDA]  low  15year	|
|	54	|	low	|	5year	|	[EBITDA]  low  5year	|
|	54	|	low	|	7year	|	[EBITDA]  low  7year	|
|	54	|	low	|	10year	|	[EBITDA]  low  10year	|
|	54	|	low	|	3year	|	[EBITDA]  low  3year	|
|	54	|	low	|	1year	|	[EBITDA]  low  1year	|
|	54	|	latest	|	last	|	[EBITDA]  latest	|
|	54	|	quarter	|	last	|	[EBITDA]  quarter	|
|	54	|	mean	|	15year	|	[EBITDA]  mean  15year	|
|	54	|	mean	|	5year	|	[EBITDA]  mean  5year	|
|	54	|	mean	|	7year	|	[EBITDA]  mean  7year	|
|	54	|	mean	|	10year	|	[EBITDA]  mean  10year	|
|	54	|	mean	|	3year	|	[EBITDA]  mean  3year	|
|	54	|	mean	|	1year	|	[EBITDA]  mean  1year	|
|	54	|	sum	|	15year	|	[EBITDA]  sum  15year	|
|	54	|	sum	|	5year	|	[EBITDA]  sum  5year	|
|	54	|	sum	|	7year	|	[EBITDA]  sum  7year	|
|	54	|	sum	|	10year	|	[EBITDA]  sum  10year	|
|	54	|	sum	|	3year	|	[EBITDA]  sum  3year	|
|	54	|	sum	|	1year	|	[EBITDA]  sum  1year	|
|	54	|	cagr	|	15year	|	[EBITDA]  cagr  15year	|
|	54	|	cagr	|	5year	|	[EBITDA]  cagr  5year	|
|	54	|	cagr	|	7year	|	[EBITDA]  cagr  7year	|
|	54	|	cagr	|	10year	|	[EBITDA]  cagr  10year	|
|	54	|	cagr	|	3year	|	[EBITDA]  cagr  3year	|
|	54	|	cagr	|	1year	|	[EBITDA]  cagr  1year	|
|	54	|	psh	|	last	|	[EBITDA]  psh	|
|	55	|	high	|	15year	|	[EBIT Operating income]  high  15year	|
|	55	|	high	|	5year	|	[EBIT Operating income]  high  5year	|
|	55	|	high	|	7year	|	[EBIT Operating income]  high  7year	|
|	55	|	high	|	10year	|	[EBIT Operating income]  high  10year	|
|	55	|	high	|	3year	|	[EBIT Operating income]  high  3year	|
|	55	|	high	|	1year	|	[EBIT Operating income]  high  1year	|
|	55	|	low	|	15year	|	[EBIT Operating income]  low  15year	|
|	55	|	low	|	5year	|	[EBIT Operating income]  low  5year	|
|	55	|	low	|	7year	|	[EBIT Operating income]  low  7year	|
|	55	|	low	|	10year	|	[EBIT Operating income]  low  10year	|
|	55	|	low	|	3year	|	[EBIT Operating income]  low  3year	|
|	55	|	low	|	1year	|	[EBIT Operating income]  low  1year	|
|	55	|	latest	|	last	|	[EBIT Operating income]  latest	|
|	55	|	quarter	|	last	|	[EBIT Operating income]  quarter	|
|	55	|	mean	|	15year	|	[EBIT Operating income]  mean  15year	|
|	55	|	mean	|	5year	|	[EBIT Operating income]  mean  5year	|
|	55	|	mean	|	7year	|	[EBIT Operating income]  mean  7year	|
|	55	|	mean	|	10year	|	[EBIT Operating income]  mean  10year	|
|	55	|	mean	|	3year	|	[EBIT Operating income]  mean  3year	|
|	55	|	mean	|	1year	|	[EBIT Operating income]  mean  1year	|
|	55	|	sum	|	15year	|	[EBIT Operating income]  sum  15year	|
|	55	|	sum	|	5year	|	[EBIT Operating income]  sum  5year	|
|	55	|	sum	|	7year	|	[EBIT Operating income]  sum  7year	|
|	55	|	sum	|	10year	|	[EBIT Operating income]  sum  10year	|
|	55	|	sum	|	3year	|	[EBIT Operating income]  sum  3year	|
|	55	|	sum	|	1year	|	[EBIT Operating income]  sum  1year	|
|	55	|	cagr	|	15year	|	[EBIT Operating income]  cagr  15year	|
|	55	|	cagr	|	5year	|	[EBIT Operating income]  cagr  5year	|
|	55	|	cagr	|	7year	|	[EBIT Operating income]  cagr  7year	|
|	55	|	cagr	|	10year	|	[EBIT Operating income]  cagr  10year	|
|	55	|	cagr	|	3year	|	[EBIT Operating income]  cagr  3year	|
|	55	|	cagr	|	1year	|	[EBIT Operating income]  cagr  1year	|
|	55	|	psh	|	last	|	[EBIT Operating income]  psh	|
|	56	|	high	|	15year	|	[Earnings Earnings]  high  15year	|
|	56	|	high	|	5year	|	[Earnings Earnings]  high  5year	|
|	56	|	high	|	7year	|	[Earnings Earnings]  high  7year	|
|	56	|	high	|	10year	|	[Earnings Earnings]  high  10year	|
|	56	|	high	|	3year	|	[Earnings Earnings]  high  3year	|
|	56	|	high	|	1year	|	[Earnings Earnings]  high  1year	|
|	56	|	low	|	15year	|	[Earnings Earnings]  low  15year	|
|	56	|	low	|	5year	|	[Earnings]  low  5year	|
|	56	|	low	|	7year	|	[Earnings]  low  7year	|
|	56	|	low	|	10year	|	[Earnings]  low  10year	|
|	56	|	low	|	3year	|	[Earnings]  low  3year	|
|	56	|	low	|	1year	|	[Earnings]  low  1year	|
|	56	|	latest	|	last	|	[Earnings]  latest	|
|	56	|	mean	|	15year	|	[Earnings]  mean  15year	|
|	56	|	mean	|	5year	|	[Earnings]  mean  5year	|
|	56	|	mean	|	7year	|	[Earnings]  mean  7year	|
|	56	|	mean	|	10year	|	[Earnings]  mean  10year	|
|	56	|	mean	|	3year	|	[Earnings]  mean  3year	|
|	56	|	mean	|	1year	|	[Earnings]  mean  1year	|
|	56	|	sum	|	15year	|	[Earnings]  sum  15year	|
|	56	|	sum	|	5year	|	[Earnings]  sum  5year	|
|	56	|	sum	|	7year	|	[Earnings]  sum  7year	|
|	56	|	sum	|	10year	|	[Earnings]  sum  10year	|
|	56	|	sum	|	3year	|	[Earnings]  sum  3year	|
|	56	|	sum	|	1year	|	[Earnings]  sum  1year	|
|	56	|	cagr	|	15year	|	[Earnings]  cagr  15year	|
|	56	|	cagr	|	5year	|	[Earnings]  cagr  5year	|
|	56	|	cagr	|	7year	|	[Earnings]  cagr  7year	|
|	56	|	cagr	|	10year	|	[Earnings]  cagr  10year	|
|	56	|	cagr	|	3year	|	[Earnings]  cagr  3year	|
|	56	|	cagr	|	1year	|	[Earnings]  cagr  1year	|
|	56	|	psh	|	last	|	[Earnings]  psh	|
|	57	|	high	|	15year	|	[Total Assets]  high  15year	|
|	57	|	high	|	5year	|	[Total Assets]  high  5year	|
|	57	|	high	|	7year	|	[Total Assets]  high  7year	|
|	57	|	high	|	10year	|	[Total Assets]  high  10year	|
|	57	|	high	|	3year	|	[Total Assets]  high  3year	|
|	57	|	high	|	1year	|	[Total Assets]  high  1year	|
|	57	|	low	|	15year	|	[Total Assets]  low  15year	|
|	57	|	low	|	5year	|	[Total Assets]  low  5year	|
|	57	|	low	|	7year	|	[Total Assets]  low  7year	|
|	57	|	low	|	10year	|	[Total Assets]  low  10year	|
|	57	|	low	|	3year	|	[Total Assets]  low  3year	|
|	57	|	low	|	1year	|	[Total Assets]  low  1year	|
|	57	|	latest	|	last	|	[Total Assets]  latest	|
|	57	|	mean	|	15year	|	[Total Assets]  mean  15year	|
|	57	|	mean	|	5year	|	[Total Assets]  mean  5year	|
|	57	|	mean	|	7year	|	[Total Assets]  mean  7year	|
|	57	|	mean	|	10year	|	[Total Assets]  mean  10year	|
|	57	|	mean	|	3year	|	[Total Assets]  mean  3year	|
|	57	|	mean	|	1year	|	[Total Assets]  mean  1year	|
|	57	|	sum	|	15year	|	[Total Assets]  sum  15year	|
|	57	|	sum	|	5year	|	[Total Assets]  sum  5year	|
|	57	|	sum	|	7year	|	[Total Assets]  sum  7year	|
|	57	|	sum	|	10year	|	[Total Assets]  sum  10year	|
|	57	|	sum	|	3year	|	[Total Assets]  sum  3year	|
|	57	|	sum	|	1year	|	[Total Assets]  sum  1year	|
|	57	|	cagr	|	15year	|	[Total Assets]  cagr  15year	|
|	57	|	cagr	|	5year	|	[Total Assets]  cagr  5year	|
|	57	|	cagr	|	7year	|	[Total Assets]  cagr  7year	|
|	57	|	cagr	|	10year	|	[Total Assets]  cagr  10year	|
|	57	|	cagr	|	3year	|	[Total Assets]  cagr  3year	|
|	57	|	cagr	|	1year	|	[Total Assets]  cagr  1year	|
|	57	|	psh	|	last	|	[Total Assets]  psh	|
|	58	|	high	|	15year	|	[Total Equity ]  high  15year	|
|	58	|	high	|	5year	|	[Total Equity ]  high  5year	|
|	58	|	high	|	7year	|	[Total Equity ]  high  7year	|
|	58	|	high	|	10year	|	[Total Equity ]  high  10year	|
|	58	|	high	|	3year	|	[Total Equity ]  high  3year	|
|	58	|	high	|	1year	|	[Total Equity ]  high  1year	|
|	58	|	low	|	15year	|	[Total Equity ]  low  15year	|
|	58	|	low	|	5year	|	[Total Equity ]  low  5year	|
|	58	|	low	|	7year	|	[Total Equity ]  low  7year	|
|	58	|	low	|	10year	|	[Total Equity ]  low  10year	|
|	58	|	low	|	3year	|	[Total Equity ]  low  3year	|
|	58	|	low	|	1year	|	[Total Equity ]  low  1year	|
|	58	|	latest	|	last	|	[Total Equity ]  latest	|
|	58	|	mean	|	15year	|	[Total Equity ]  mean  15year	|
|	58	|	mean	|	5year	|	[Total Equity ]  mean  5year	|
|	58	|	mean	|	7year	|	[Total Equity ]  mean  7year	|
|	58	|	mean	|	10year	|	[Total Equity ]  mean  10year	|
|	58	|	mean	|	3year	|	[Total Equity ]  mean  3year	|
|	58	|	mean	|	1year	|	[Total Equity ]  mean  1year	|
|	58	|	sum	|	15year	|	[Total Equity ]  sum  15year	|
|	58	|	sum	|	5year	|	[Total Equity ]  sum  5year	|
|	58	|	sum	|	7year	|	[Total Equity ]  sum  7year	|
|	58	|	sum	|	10year	|	[Total Equity ]  sum  10year	|
|	58	|	sum	|	3year	|	[Total Equity ]  sum  3year	|
|	58	|	sum	|	1year	|	[Total Equity ]  sum  1year	|
|	58	|	cagr	|	15year	|	[Total Equity ]  cagr  15year	|
|	58	|	cagr	|	5year	|	[Total Equity ]  cagr  5year	|
|	58	|	cagr	|	7year	|	[Total Equity ]  cagr  7year	|
|	58	|	cagr	|	10year	|	[Total Equity ]  cagr  10year	|
|	58	|	cagr	|	3year	|	[Total Equity ]  cagr  3year	|
|	58	|	cagr	|	1year	|	[Total Equity ]  cagr  1year	|
|	58	|	psh	|	last	|	[Total Equity ]  psh	|
|	6	|	high	|	15year	|	[Earnings/share]  high  15year	|
|	6	|	high	|	5year	|	[Earnings/share]  high  5year	|
|	6	|	high	|	7year	|	[Earnings/share]  high  7year	|
|	6	|	high	|	10year	|	[Earnings/share]  high  10year	|
|	6	|	high	|	3year	|	[Earnings/share]  high  3year	|
|	6	|	high	|	1year	|	[Earnings/share]  high  1year	|
|	6	|	latest	|	last	|	[Earnings/share]  latest	|
|	6	|	low	|	15year	|	[Earnings/share]  low  15year	|
|	6	|	low	|	5year	|	[Earnings/share]  low  5year	|
|	6	|	low	|	7year	|	[Earnings/share]  low  7year	|
|	6	|	low	|	10year	|	[Earnings/share]  low  10year	|
|	6	|	low	|	3year	|	[Earnings/share]  low  3year	|
|	6	|	low	|	1year	|	[Earnings/share]  low  1year	|
|	6	|	mean	|	15year	|	[Earnings/share]  mean  15year	|
|	6	|	mean	|	5year	|	[Earnings/share]  mean  5year	|
|	6	|	mean	|	7year	|	[Earnings/share]  mean  7year	|
|	6	|	mean	|	10year	|	[Earnings/share]  mean  10year	|
|	6	|	mean	|	3year	|	[Earnings/share]  mean  3year	|
|	6	|	mean	|	1year	|	[Earnings/share]  mean  1year	|
|	6	|	sum	|	15year	|	[Earnings/share]  sum  15year	|
|	6	|	sum	|	5year	|	[Earnings/share]  sum  5year	|
|	6	|	sum	|	7year	|	[Earnings/share]  sum  7year	|
|	6	|	sum	|	10year	|	[Earnings/share]  sum  10year	|
|	6	|	sum	|	3year	|	[Earnings/share]  sum  3year	|
|	6	|	sum	|	1year	|	[Earnings/share]  sum  1year	|
|	6	|	cagr	|	15year	|	[Earnings/share]  cagr  15year	|
|	6	|	cagr	|	5year	|	[Earnings/share]  cagr  5year	|
|	6	|	cagr	|	7year	|	[Earnings/share]  cagr  7year	|
|	6	|	cagr	|	10year	|	[Earnings/share]  cagr  10year	|
|	6	|	cagr	|	3year	|	[Earnings/share]  cagr  3year	|
|	6	|	cagr	|	1year	|	[Earnings/share]  cagr  1year	|
|	60	|	high	|	15year	|	[Net Debt]  high  15year	|
|	60	|	high	|	5year	|	[Net Debt]  high  5year	|
|	60	|	high	|	7year	|	[Net Debt]  high  7year	|
|	60	|	high	|	10year	|	[Net Debt]  high  10year	|
|	60	|	high	|	3year	|	[Net Debt]  high  3year	|
|	60	|	high	|	1year	|	[Net Debt]  high  1year	|
|	60	|	low	|	15year	|	[Net Debt]  low  15year	|
|	60	|	low	|	5year	|	[Net Debt]  low  5year	|
|	60	|	low	|	7year	|	[Net Debt]  low  7year	|
|	60	|	low	|	10year	|	[Net Debt]  low  10year	|
|	60	|	low	|	3year	|	[Net Debt]  low  3year	|
|	60	|	low	|	1year	|	[Net Debt]  low  1year	|
|	60	|	latest	|	last	|	[Net Debt]  latest	|
|	60	|	quarter	|	last	|	[Net Debt]  quarter	|
|	60	|	mean	|	15year	|	[Net Debt]  mean  15year	|
|	60	|	mean	|	5year	|	[Net Debt]  mean  5year	|
|	60	|	mean	|	7year	|	[Net Debt]  mean  7year	|
|	60	|	mean	|	10year	|	[Net Debt]  mean  10year	|
|	60	|	mean	|	3year	|	[Net Debt]  mean  3year	|
|	60	|	mean	|	1year	|	[Net Debt]  mean  1year	|
|	60	|	sum	|	15year	|	[Net Debt]  sum  15year	|
|	60	|	sum	|	5year	|	[Net Debt]  sum  5year	|
|	60	|	sum	|	7year	|	[Net Debt]  sum  7year	|
|	60	|	sum	|	10year	|	[Net Debt]  sum  10year	|
|	60	|	sum	|	3year	|	[Net Debt]  sum  3year	|
|	60	|	sum	|	1year	|	[Net Debt]  sum  1year	|
|	60	|	cagr	|	15year	|	[Net Debt]  cagr  15year	|
|	60	|	cagr	|	5year	|	[Net Debt]  cagr  5year	|
|	60	|	cagr	|	7year	|	[Net Debt]  cagr  7year	|
|	60	|	cagr	|	10year	|	[Net Debt]  cagr  10year	|
|	60	|	cagr	|	3year	|	[Net Debt]  cagr  3year	|
|	60	|	cagr	|	1year	|	[Net Debt]  cagr  1year	|
|	60	|	psh	|	last	|	[Net Debt]  psh	|
|	61	|	high	|	15year	|	[Number of Shares]  high  15year	|
|	61	|	high	|	5year	|	[Number of Shares]  high  5year	|
|	61	|	high	|	7year	|	[Number of Shares]  high  7year	|
|	61	|	high	|	10year	|	[Number of Shares]  high  10year	|
|	61	|	high	|	3year	|	[Number of Shares]  high  3year	|
|	61	|	high	|	1year	|	[Number of Shares]  high  1year	|
|	61	|	latest	|	last	|	[Number of Shares]  latest	|
|	61	|	low	|	15year	|	[Number of Shares]  low  15year	|
|	61	|	low	|	5year	|	[Number of Shares]  low  5year	|
|	61	|	low	|	7year	|	[Number of Shares]  low  7year	|
|	61	|	low	|	10year	|	[Number of Shares]  low  10year	|
|	61	|	low	|	3year	|	[Number of Shares]  low  3year	|
|	61	|	low	|	1year	|	[Number of Shares]  low  1year	|
|	61	|	mean	|	15year	|	[Number of Shares]  mean  15year	|
|	61	|	mean	|	5year	|	[Number of Shares]  mean  5year	|
|	61	|	mean	|	7year	|	[Number of Shares]  mean  7year	|
|	61	|	mean	|	10year	|	[Number of Shares]  mean  10year	|
|	61	|	mean	|	3year	|	[Number of Shares]  mean  3year	|
|	61	|	mean	|	1year	|	[Number of Shares]  mean  1year	|
|	61	|	cagr	|	15year	|	[Number of Shares]  cagr  15year	|
|	61	|	cagr	|	5year	|	[Number of Shares]  cagr  5year	|
|	61	|	cagr	|	7year	|	[Number of Shares]  cagr  7year	|
|	61	|	cagr	|	10year	|	[Number of Shares]  cagr  10year	|
|	61	|	cagr	|	3year	|	[Number of Shares]  cagr  3year	|
|	61	|	cagr	|	1year	|	[Number of Shares]  cagr  1year	|
|	62	|	high	|	15year	|	[Operating Cash Flow]  high  15year	|
|	62	|	high	|	5year	|	[Operating Cash Flow]  high  5year	|
|	62	|	high	|	7year	|	[Operating Cash Flow]  high  7year	|
|	62	|	high	|	10year	|	[Operating Cash Flow]  high  10year	|
|	62	|	high	|	3year	|	[Operating Cash Flow]  high  3year	|
|	62	|	high	|	1year	|	[Operating Cash Flow]  high  1year	|
|	62	|	low	|	15year	|	[Operating Cash Flow]  low  15year	|
|	62	|	low	|	5year	|	[Operating Cash Flow]  low  5year	|
|	62	|	low	|	7year	|	[Operating Cash Flow]  low  7year	|
|	62	|	low	|	10year	|	[Operating Cash Flow]  low  10year	|
|	62	|	low	|	3year	|	[Operating Cash Flow]  low  3year	|
|	62	|	low	|	1year	|	[Operating Cash Flow]  low  1year	|
|	62	|	latest	|	last	|	[Operating Cash Flow]  latest	|
|	62	|	mean	|	15year	|	[Operating Cash Flow]  mean  15year	|
|	62	|	mean	|	5year	|	[Operating Cash Flow]  mean  5year	|
|	62	|	mean	|	7year	|	[Operating Cash Flow]  mean  7year	|
|	62	|	mean	|	10year	|	[Operating Cash Flow]  mean  10year	|
|	62	|	mean	|	3year	|	[Operating Cash Flow]  mean  3year	|
|	62	|	mean	|	1year	|	[Operating Cash Flow]  mean  1year	|
|	62	|	sum	|	15year	|	[Operating Cash Flow]  sum  15year	|
|	62	|	sum	|	5year	|	[Operating Cash Flow]  sum  5year	|
|	62	|	sum	|	7year	|	[Operating Cash Flow]  sum  7year	|
|	62	|	sum	|	10year	|	[Operating Cash Flow]  sum  10year	|
|	62	|	sum	|	3year	|	[Operating Cash Flow]  sum  3year	|
|	62	|	sum	|	1year	|	[Operating Cash Flow]  sum  1year	|
|	62	|	cagr	|	15year	|	[Operating Cash Flow]  cagr  15year	|
|	62	|	cagr	|	5year	|	[Operating Cash Flow]  cagr  5year	|
|	62	|	cagr	|	7year	|	[Operating Cash Flow]  cagr  7year	|
|	62	|	cagr	|	10year	|	[Operating Cash Flow]  cagr  10year	|
|	62	|	cagr	|	3year	|	[Operating Cash Flow]  cagr  3year	|
|	62	|	cagr	|	1year	|	[Operating Cash Flow]  cagr  1year	|
|	62	|	psh	|	last	|	[Operating Cash Flow]  psh	|
|	63	|	high	|	15year	|	[Free Cash Flow]  high  15year	|
|	63	|	high	|	5year	|	[Free Cash Flow]  high  5year	|
|	63	|	high	|	7year	|	[Free Cash Flow]  high  7year	|
|	63	|	high	|	10year	|	[Free Cash Flow]  high  10year	|
|	63	|	high	|	3year	|	[Free Cash Flow]  high  3year	|
|	63	|	high	|	1year	|	[Free Cash Flow]  high  1year	|
|	63	|	low	|	15year	|	[Free Cash Flow]  low  15year	|
|	63	|	low	|	5year	|	[Free Cash Flow]  low  5year	|
|	63	|	low	|	7year	|	[Free Cash Flow]  low  7year	|
|	63	|	low	|	10year	|	[Free Cash Flow]  low  10year	|
|	63	|	low	|	3year	|	[Free Cash Flow]  low  3year	|
|	63	|	low	|	1year	|	[Free Cash Flow]  low  1year	|
|	63	|	latest	|	last	|	[Free Cash Flow]  latest	|
|	63	|	mean	|	15year	|	[Free Cash Flow]  mean  15year	|
|	63	|	mean	|	5year	|	[Free Cash Flow]  mean  5year	|
|	63	|	mean	|	7year	|	[Free Cash Flow]  mean  7year	|
|	63	|	mean	|	10year	|	[Free Cash Flow]  mean  10year	|
|	63	|	mean	|	3year	|	[Free Cash Flow]  mean  3year	|
|	63	|	mean	|	1year	|	[Free Cash Flow]  mean  1year	|
|	63	|	sum	|	15year	|	[Free Cash Flow]  sum  15year	|
|	63	|	sum	|	5year	|	[Free Cash Flow]  sum  5year	|
|	63	|	sum	|	7year	|	[Free Cash Flow]  sum  7year	|
|	63	|	sum	|	10year	|	[Free Cash Flow]  sum  10year	|
|	63	|	sum	|	3year	|	[Free Cash Flow]  sum  3year	|
|	63	|	sum	|	1year	|	[Free Cash Flow]  sum  1year	|
|	63	|	cagr	|	15year	|	[Free Cash Flow]  cagr  15year	|
|	63	|	cagr	|	5year	|	[Free Cash Flow]  cagr  5year	|
|	63	|	cagr	|	7year	|	[Free Cash Flow]  cagr  7year	|
|	63	|	cagr	|	10year	|	[Free Cash Flow]  cagr  10year	|
|	63	|	cagr	|	3year	|	[Free Cash Flow]  cagr  3year	|
|	63	|	cagr	|	1year	|	[Free Cash Flow]  cagr  1year	|
|	63	|	psh	|	last	|	[Free Cash Flow]  psh	|
|	64	|	high	|	15year	|	[Capex]  high  15year	|
|	64	|	high	|	5year	|	[Capex]  high  5year	|
|	64	|	high	|	7year	|	[Capex]  high  7year	|
|	64	|	high	|	10year	|	[Capex]  high  10year	|
|	64	|	high	|	3year	|	[Capex]  high  3year	|
|	64	|	high	|	1year	|	[Capex]  high  1year	|
|	64	|	low	|	15year	|	[Capex]  low  15year	|
|	64	|	low	|	5year	|	[Capex]  low  5year	|
|	64	|	low	|	7year	|	[Capex]  low  7year	|
|	64	|	low	|	10year	|	[Capex]  low  10year	|
|	64	|	low	|	3year	|	[Capex]  low  3year	|
|	64	|	low	|	1year	|	[Capex]  low  1year	|
|	64	|	latest	|	last	|	[Capex]  latest	|
|	64	|	mean	|	15year	|	[Capex]  mean  15year	|
|	64	|	mean	|	5year	|	[Capex]  mean  5year	|
|	64	|	mean	|	7year	|	[Capex]  mean  7year	|
|	64	|	mean	|	10year	|	[Capex]  mean  10year	|
|	64	|	mean	|	3year	|	[Capex]  mean  3year	|
|	64	|	mean	|	1year	|	[Capex]  mean  1year	|
|	64	|	sum	|	15year	|	[Capex]  sum  15year	|
|	64	|	sum	|	5year	|	[Capex]  sum  5year	|
|	64	|	sum	|	7year	|	[Capex]  sum  7year	|
|	64	|	sum	|	10year	|	[Capex]  sum  10year	|
|	64	|	sum	|	3year	|	[Capex]  sum  3year	|
|	64	|	sum	|	1year	|	[Capex]  sum  1year	|
|	64	|	cagr	|	15year	|	[Capex]  cagr  15year	|
|	64	|	cagr	|	5year	|	[Capex]  cagr  5year	|
|	64	|	cagr	|	7year	|	[Capex]  cagr  7year	|
|	64	|	cagr	|	10year	|	[Capex]  cagr  10year	|
|	64	|	cagr	|	3year	|	[Capex]  cagr  3year	|
|	64	|	cagr	|	1year	|	[Capex]  cagr  1year	|
|	64	|	psh	|	last	|	[Capex]  psh	|
|	65	|	high	|	15year	|	[Cash flow for the year]  high  15year	|
|	65	|	high	|	5year	|	[Cash flow for the year]  high  5year	|
|	65	|	high	|	7year	|	[Cash flow for the year]  high  7year	|
|	65	|	high	|	10year	|	[Cash flow for the year]  high  10year	|
|	65	|	high	|	3year	|	[Cash flow for the year]  high  3year	|
|	65	|	high	|	1year	|	[Cash flow for the year]  high  1year	|
|	65	|	low	|	15year	|	[Cash flow for the year]  low  15year	|
|	65	|	low	|	5year	|	[Cash flow for the year]  low  5year	|
|	65	|	low	|	7year	|	[Cash flow for the year]  low  7year	|
|	65	|	low	|	10year	|	[Cash flow for the year]  low  10year	|
|	65	|	low	|	3year	|	[Cash flow for the year]  low  3year	|
|	65	|	low	|	1year	|	[Cash flow for the year]  low  1year	|
|	65	|	latest	|	last	|	[Cash flow for the year]  latest	|
|	65	|	mean	|	15year	|	[Cash flow for the year]  mean  15year	|
|	65	|	mean	|	5year	|	[Cash flow for the year]  mean  5year	|
|	65	|	mean	|	7year	|	[Cash flow for the year]  mean  7year	|
|	65	|	mean	|	10year	|	[Cash flow for the year]  mean  10year	|
|	65	|	mean	|	3year	|	[Cash flow for the year]  mean  3year	|
|	65	|	mean	|	1year	|	[Cash flow for the year]  mean  1year	|
|	65	|	sum	|	15year	|	[Cash flow for the year]  sum  15year	|
|	65	|	sum	|	5year	|	[Cash flow for the year]  sum  5year	|
|	65	|	sum	|	7year	|	[Cash flow for the year]  sum  7year	|
|	65	|	sum	|	10year	|	[Cash flow for the year]  sum  10year	|
|	65	|	sum	|	3year	|	[Cash flow for the year]  sum  3year	|
|	65	|	sum	|	1year	|	[Cash flow for the year]  sum  1year	|
|	65	|	cagr	|	15year	|	[Cash flow for the year]  cagr  15year	|
|	65	|	cagr	|	5year	|	[Cash flow for the year]  cagr  5year	|
|	65	|	cagr	|	7year	|	[Cash flow for the year]  cagr  7year	|
|	65	|	cagr	|	10year	|	[Cash flow for the year]  cagr  10year	|
|	65	|	cagr	|	3year	|	[Cash flow for the year]  cagr  3year	|
|	65	|	cagr	|	1year	|	[Cash flow for the year]  cagr  1year	|
|	65	|	psh	|	last	|	[Cash flow for the year]  psh	|
|	66	|	high	|	15year	|	[Ordinary Dividend]  high  15year	|
|	66	|	high	|	5year	|	[Ordinary Dividend]  high  5year	|
|	66	|	high	|	7year	|	[Ordinary Dividend]  high  7year	|
|	66	|	high	|	10year	|	[Ordinary Dividend]  high  10year	|
|	66	|	high	|	3year	|	[Ordinary Dividend]  high  3year	|
|	66	|	high	|	1year	|	[Ordinary Dividend]  high  1year	|
|	66	|	latest	|	last	|	[Ordinary Dividend]  latest	|
|	66	|	low	|	15year	|	[Ordinary Dividend]  low  15year	|
|	66	|	low	|	5year	|	[Ordinary Dividend]  low  5year	|
|	66	|	low	|	7year	|	[Ordinary Dividend]  low  7year	|
|	66	|	low	|	10year	|	[Ordinary Dividend]  low  10year	|
|	66	|	low	|	3year	|	[Ordinary Dividend]  low  3year	|
|	66	|	low	|	1year	|	[Ordinary Dividend]  low  1year	|
|	66	|	mean	|	15year	|	[Ordinary Dividend]  mean  15year	|
|	66	|	mean	|	5year	|	[Ordinary Dividend]  mean  5year	|
|	66	|	mean	|	7year	|	[Ordinary Dividend]  mean  7year	|
|	66	|	mean	|	10year	|	[Ordinary Dividend]  mean  10year	|
|	66	|	mean	|	3year	|	[Ordinary Dividend]  mean  3year	|
|	66	|	mean	|	1year	|	[Ordinary Dividend]  mean  1year	|
|	66	|	sum	|	15year	|	[Ordinary Dividend]  sum  15year	|
|	66	|	sum	|	5year	|	[Ordinary Dividend]  sum  5year	|
|	66	|	sum	|	7year	|	[Ordinary Dividend]  sum  7year	|
|	66	|	sum	|	10year	|	[Ordinary Dividend]  sum  10year	|
|	66	|	sum	|	3year	|	[Ordinary Dividend]  sum  3year	|
|	66	|	sum	|	1year	|	[Ordinary Dividend]  sum  1year	|
|	66	|	cagr	|	15year	|	[Ordinary Dividend]  cagr  15year	|
|	66	|	cagr	|	5year	|	[Ordinary Dividend]  cagr  5year	|
|	66	|	cagr	|	7year	|	[Ordinary Dividend]  cagr  7year	|
|	66	|	cagr	|	10year	|	[Ordinary Dividend]  cagr  10year	|
|	66	|	cagr	|	3year	|	[Ordinary Dividend]  cagr  3year	|
|	66	|	cagr	|	1year	|	[Ordinary Dividend]  cagr  1year	|
|	7	|	high	|	15year	|	[Dividend]  high  15year	|
|	7	|	high	|	5year	|	[Dividend]  high  5year	|
|	7	|	high	|	7year	|	[Dividend]  high  7year	|
|	7	|	high	|	10year	|	[Dividend]  high  10year	|
|	7	|	high	|	3year	|	[Dividend]  high  3year	|
|	7	|	high	|	1year	|	[Dividend]  high  1year	|
|	7	|	latest	|	last	|	[Dividend]  latest	|
|	7	|	low	|	15year	|	[Dividend]  low  15year	|
|	7	|	low	|	5year	|	[Dividend]  low  5year	|
|	7	|	low	|	7year	|	[Dividend]  low  7year	|
|	7	|	low	|	10year	|	[Dividend]  low  10year	|
|	7	|	low	|	3year	|	[Dividend]  low  3year	|
|	7	|	low	|	1year	|	[Dividend]  low  1year	|
|	7	|	mean	|	15year	|	[Dividend]  mean  15year	|
|	7	|	mean	|	5year	|	[Dividend]  mean  5year	|
|	7	|	mean	|	7year	|	[Dividend]  mean  7year	|
|	7	|	mean	|	10year	|	[Dividend]  mean  10year	|
|	7	|	mean	|	3year	|	[Dividend]  mean  3year	|
|	7	|	mean	|	1year	|	[Dividend]  mean  1year	|
|	7	|	sum	|	15year	|	[Dividend]  sum  15year	|
|	7	|	sum	|	5year	|	[Dividend]  sum  5year	|
|	7	|	sum	|	7year	|	[Dividend]  sum  7year	|
|	7	|	sum	|	10year	|	[Dividend]  sum  10year	|
|	7	|	sum	|	3year	|	[Dividend]  sum  3year	|
|	7	|	sum	|	1year	|	[Dividend]  sum  1year	|
|	7	|	cagr	|	15year	|	[Dividend]  cagr  15year	|
|	7	|	cagr	|	5year	|	[Dividend]  cagr  5year	|
|	7	|	cagr	|	7year	|	[Dividend]  cagr  7year	|
|	7	|	cagr	|	10year	|	[Dividend]  cagr  10year	|
|	7	|	cagr	|	3year	|	[Dividend]  cagr  3year	|
|	7	|	cagr	|	1year	|	[Dividend]  cagr  1year	|
|	74	|	high	|	15year	|	[P/EBITDA]  high  15year	|
|	74	|	high	|	5year	|	[P/EBITDA]  high  5year	|
|	74	|	high	|	7year	|	[P/EBITDA]  high  7year	|
|	74	|	high	|	10year	|	[P/EBITDA]  high  10year	|
|	74	|	high	|	3year	|	[P/EBITDA]  high  3year	|
|	74	|	high	|	1year	|	[P/EBITDA]  high  1year	|
|	74	|	latest	|	last	|	[P/EBITDA]  latest	|
|	74	|	low	|	15year	|	[P/EBITDA]  low  15year	|
|	74	|	low	|	5year	|	[P/EBITDA]  low  5year	|
|	74	|	low	|	7year	|	[P/EBITDA]  low  7year	|
|	74	|	low	|	10year	|	[P/EBITDA]  low  10year	|
|	74	|	low	|	3year	|	[P/EBITDA]  low  3year	|
|	74	|	low	|	1year	|	[P/EBITDA]  low  1year	|
|	74	|	mean	|	15year	|	[P/EBITDA]  mean  15year	|
|	74	|	mean	|	5year	|	[P/EBITDA]  mean  5year	|
|	74	|	mean	|	7year	|	[P/EBITDA]  mean  7year	|
|	74	|	mean	|	10year	|	[P/EBITDA]  mean  10year	|
|	74	|	mean	|	3year	|	[P/EBITDA]  mean  3year	|
|	74	|	mean	|	1year	|	[P/EBITDA]  mean  1year	|
|	74	|	cagr	|	15year	|	[P/EBITDA]  cagr  15year	|
|	74	|	cagr	|	5year	|	[P/EBITDA]  cagr  5year	|
|	74	|	cagr	|	7year	|	[P/EBITDA]  cagr  7year	|
|	74	|	cagr	|	10year	|	[P/EBITDA]  cagr  10year	|
|	74	|	cagr	|	3year	|	[P/EBITDA]  cagr  3year	|
|	74	|	cagr	|	1year	|	[P/EBITDA]  cagr  1year	|
|	75	|	high	|	15year	|	[P/EBIT]  high  15year	|
|	75	|	high	|	5year	|	[P/EBIT]  high  5year	|
|	75	|	high	|	7year	|	[P/EBIT]  high  7year	|
|	75	|	high	|	10year	|	[P/EBIT]  high  10year	|
|	75	|	high	|	3year	|	[P/EBIT]  high  3year	|
|	75	|	high	|	1year	|	[P/EBIT]  high  1year	|
|	75	|	latest	|	last	|	[P/EBIT]  latest	|
|	75	|	low	|	15year	|	[P/EBIT]  low  15year	|
|	75	|	low	|	5year	|	[P/EBIT]  low  5year	|
|	75	|	low	|	7year	|	[P/EBIT]  low  7year	|
|	75	|	low	|	10year	|	[P/EBIT]  low  10year	|
|	75	|	low	|	3year	|	[P/EBIT]  low  3year	|
|	75	|	low	|	1year	|	[P/EBIT]  low  1year	|
|	75	|	mean	|	15year	|	[P/EBIT]  mean  15year	|
|	75	|	mean	|	5year	|	[P/EBIT]  mean  5year	|
|	75	|	mean	|	7year	|	[P/EBIT]  mean  7year	|
|	75	|	mean	|	10year	|	[P/EBIT]  mean  10year	|
|	75	|	mean	|	3year	|	[P/EBIT]  mean  3year	|
|	75	|	mean	|	1year	|	[P/EBIT]  mean  1year	|
|	75	|	cagr	|	15year	|	[P/EBIT]  cagr  15year	|
|	75	|	cagr	|	5year	|	[P/EBIT]  cagr  5year	|
|	75	|	cagr	|	7year	|	[P/EBIT]  cagr  7year	|
|	75	|	cagr	|	10year	|	[P/EBIT]  cagr  10year	|
|	75	|	cagr	|	3year	|	[P/EBIT]  cagr  3year	|
|	75	|	cagr	|	1year	|	[P/EBIT]  cagr  1year	|
|	76	|	high	|	15year	|	[P/FCF]  high  15year	|
|	76	|	high	|	5year	|	[P/FCF]  high  5year	|
|	76	|	high	|	7year	|	[P/FCF]  high  7year	|
|	76	|	high	|	10year	|	[P/FCF]  high  10year	|
|	76	|	high	|	3year	|	[P/FCF]  high  3year	|
|	76	|	high	|	1year	|	[P/FCF]  high  1year	|
|	76	|	latest	|	last	|	[P/FCF]  latest	|
|	76	|	low	|	15year	|	[P/FCF]  low  15year	|
|	76	|	low	|	5year	|	[P/FCF]  low  5year	|
|	76	|	low	|	7year	|	[P/FCF]  low  7year	|
|	76	|	low	|	10year	|	[P/FCF]  low  10year	|
|	76	|	low	|	3year	|	[P/FCF]  low  3year	|
|	76	|	low	|	1year	|	[P/FCF]  low  1year	|
|	76	|	mean	|	15year	|	[P/FCF]  mean  15year	|
|	76	|	mean	|	5year	|	[P/FCF]  mean  5year	|
|	76	|	mean	|	7year	|	[P/FCF]  mean  7year	|
|	76	|	mean	|	10year	|	[P/FCF]  mean  10year	|
|	76	|	mean	|	3year	|	[P/FCF]  mean  3year	|
|	76	|	mean	|	1year	|	[P/FCF]  mean  1year	|
|	76	|	cagr	|	15year	|	[P/FCF]  cagr  15year	|
|	76	|	cagr	|	5year	|	[P/FCF]  cagr  5year	|
|	76	|	cagr	|	7year	|	[P/FCF]  cagr  7year	|
|	76	|	cagr	|	10year	|	[P/FCF]  cagr  10year	|
|	76	|	cagr	|	3year	|	[P/FCF]  cagr  3year	|
|	76	|	cagr	|	1year	|	[P/FCF]  cagr  1year	|
|	78	|	high	|	15year	|	[EV/OCF]  high  15year	|
|	78	|	high	|	5year	|	[EV/OCF]  high  5year	|
|	78	|	high	|	7year	|	[EV/OCF]  high  7year	|
|	78	|	high	|	10year	|	[EV/OCF]  high  10year	|
|	78	|	high	|	3year	|	[EV/OCF]  high  3year	|
|	78	|	high	|	1year	|	[EV/OCF]  high  1year	|
|	78	|	latest	|	last	|	[EV/OCF]  latest	|
|	78	|	low	|	15year	|	[EV/OCF]  low  15year	|
|	78	|	low	|	5year	|	[EV/OCF]  low  5year	|
|	78	|	low	|	7year	|	[EV/OCF]  low  7year	|
|	78	|	low	|	10year	|	[EV/OCF]  low  10year	|
|	78	|	low	|	3year	|	[EV/OCF]  low  3year	|
|	78	|	low	|	1year	|	[EV/OCF]  low  1year	|
|	78	|	mean	|	15year	|	[EV/OCF]  mean  15year	|
|	78	|	mean	|	5year	|	[EV/OCF]  mean  5year	|
|	78	|	mean	|	7year	|	[EV/OCF]  mean  7year	|
|	78	|	mean	|	10year	|	[EV/OCF]  mean  10year	|
|	78	|	mean	|	3year	|	[EV/OCF]  mean  3year	|
|	78	|	mean	|	1year	|	[EV/OCF]  mean  1year	|
|	78	|	cagr	|	15year	|	[EV/OCF]  cagr  15year	|
|	78	|	cagr	|	5year	|	[EV/OCF]  cagr  5year	|
|	78	|	cagr	|	7year	|	[EV/OCF]  cagr  7year	|
|	78	|	cagr	|	10year	|	[EV/OCF]  cagr  10year	|
|	78	|	cagr	|	3year	|	[EV/OCF]  cagr  3year	|
|	78	|	cagr	|	1year	|	[EV/OCF]  cagr  1year	|
|	8	|	high	|	15year	|	[Book value/share]  high  15year	|
|	8	|	high	|	5year	|	[Book value/share]  high  5year	|
|	8	|	high	|	7year	|	[Book value/share]  high  7year	|
|	8	|	high	|	10year	|	[Book value/share]  high  10year	|
|	8	|	high	|	3year	|	[Book value/share]  high  3year	|
|	8	|	high	|	1year	|	[Book value/share]  high  1year	|
|	8	|	latest	|	last	|	[Book value/share]  latest	|
|	8	|	low	|	15year	|	[Book value/share]  low  15year	|
|	8	|	low	|	5year	|	[Book value/share]  low  5year	|
|	8	|	low	|	7year	|	[Book value/share]  low  7year	|
|	8	|	low	|	10year	|	[Book value/share]  low  10year	|
|	8	|	low	|	3year	|	[Book value/share]  low  3year	|
|	8	|	low	|	1year	|	[Book value/share]  low  1year	|
|	8	|	mean	|	15year	|	[Book value/share]  mean  15year	|
|	8	|	mean	|	5year	|	[Book value/share]  mean  5year	|
|	8	|	mean	|	7year	|	[Book value/share]  mean  7year	|
|	8	|	mean	|	10year	|	[Book value/share]  mean  10year	|
|	8	|	mean	|	3year	|	[Book value/share]  mean  3year	|
|	8	|	mean	|	1year	|	[Book value/share]  mean  1year	|
|	8	|	sum	|	15year	|	[Book value/share]  sum  15year	|
|	8	|	sum	|	5year	|	[Book value/share]  sum  5year	|
|	8	|	sum	|	7year	|	[Book value/share]  sum  7year	|
|	8	|	sum	|	10year	|	[Book value/share]  sum  10year	|
|	8	|	sum	|	3year	|	[Book value/share]  sum  3year	|
|	8	|	sum	|	1year	|	[Book value/share]  sum  1year	|
|	8	|	cagr	|	15year	|	[Book value/share]  cagr  15year	|
|	8	|	cagr	|	5year	|	[Book value/share]  cagr  5year	|
|	8	|	cagr	|	7year	|	[Book value/share]  cagr  7year	|
|	8	|	cagr	|	10year	|	[Book value/share]  cagr  10year	|
|	8	|	cagr	|	3year	|	[Book value/share]  cagr  3year	|
|	8	|	cagr	|	1year	|	[Book value/share]  cagr  1year	|
|	9	|	high	|	15year	|	[P/(E)x]  high  15year	|
|	9	|	high	|	5year	|	[P/(E)x]  high  5year	|
|	9	|	high	|	7year	|	[P/(E)x]  high  7year	|
|	9	|	high	|	10year	|	[P/(E)x]  high  10year	|
|	9	|	high	|	3year	|	[P/(E)x]  high  3year	|
|	9	|	latest	|	last	|	[P/(E)x]  latest	|
|	9	|	low	|	15year	|	[P/(E)x]  low  15year	|
|	9	|	low	|	5year	|	[P/(E)x]  low  5year	|
|	9	|	low	|	7year	|	[P/(E)x]  low  7year	|
|	9	|	low	|	10year	|	[P/(E)x]  low  10year	|
|	9	|	low	|	3year	|	[P/(E)x]  low  3year	|
|	9	|	mean	|	15year	|	[P/(E)x]  mean  15year	|
|	9	|	mean	|	5year	|	[P/(E)x]  mean  5year	|
|	9	|	mean	|	7year	|	[P/(E)x]  mean  7year	|
|	9	|	mean	|	10year	|	[P/(E)x]  mean  10year	|
|	9	|	mean	|	3year	|	[P/(E)x]  mean  3year	|
|	92	|	high	|	15year	|	[Intang.assets-%]  high  15year	|
|	92	|	high	|	5year	|	[Intang.assets-%]  high  5year	|
|	92	|	high	|	7year	|	[Intang.assets-%]  high  7year	|
|	92	|	high	|	10year	|	[Intang.assets-%]  high  10year	|
|	92	|	high	|	3year	|	[Intang.assets-%]  high  3year	|
|	92	|	high	|	1year	|	[Intang.assets-%]  high  1year	|
|	92	|	latest	|	last	|	[Intang.assets-%]  latest 	|
|	92	|	low	|	15year	|	[Intang.assets-%]  low  15year	|
|	92	|	low	|	5year	|	[Intang.assets-%]  low  5year	|
|	92	|	low	|	7year	|	[Intang.assets-%]  low  7year	|
|	92	|	low	|	10year	|	[Intang.assets-%]  low  10year	|
|	92	|	low	|	3year	|	[Intang.assets-%]  low  3year	|
|	92	|	low	|	1year	|	[Intang.assets-%]  low  1year	|
|	92	|	mean	|	15year	|	[Intang.assets-%]  mean  15year	|
|	92	|	mean	|	5year	|	[Intang.assets-%]  mean  5year	|
|	92	|	mean	|	7year	|	[Intang.assets-%]  mean  7year	|
|	92	|	mean	|	10year	|	[Intang.assets-%]  mean  10year	|
|	92	|	mean	|	3year	|	[Intang.assets-%]  mean  3year	|
|	92	|	mean	|	1year	|	[Intang.assets-%]  mean  1year	|
|	92	|	cagr	|	15year	|	[Intang.assets-%]  cagr  15year	|
|	92	|	cagr	|	5year	|	[Intang.assets-%]  cagr  5year	|
|	92	|	cagr	|	7year	|	[Intang.assets-%]  cagr  7year	|
|	92	|	cagr	|	10year	|	[Intang.assets-%]  cagr  10year	|
|	92	|	cagr	|	3year	|	[Intang.assets-%]  cagr  3year	|
|	92	|	cagr	|	1year	|	[Intang.assets-%]  cagr  1year	|
|	93	|	high	|	15year	|	[Workingcapital-%]  high  15year	|
|	93	|	high	|	5year	|	[Workingcapital-%]  high  5year	|
|	93	|	high	|	7year	|	[Workingcapital-%]  high  7year	|
|	93	|	high	|	10year	|	[Workingcapital-%]  high  10year	|
|	93	|	high	|	3year	|	[Workingcapital-%]  high  3year	|
|	93	|	high	|	1year	|	[Workingcapital-%]  high  1year	|
|	93	|	latest	|	last	|	[Workingcapital-%]  latest	|
|	93	|	low	|	15year	|	[Workingcapital-%]  low  15year	|
|	93	|	low	|	5year	|	[Workingcapital-%]  low  5year	|
|	93	|	low	|	7year	|	[Workingcapital-%]  low  7year	|
|	93	|	low	|	10year	|	[Workingcapital-%]  low  10year	|
|	93	|	low	|	3year	|	[Workingcapital-%]  low  3year	|
|	93	|	low	|	1year	|	[Workingcapital-%]  low  1year	|
|	93	|	mean	|	15year	|	[Workingcapital-%]  mean  15year	|
|	93	|	mean	|	5year	|	[Workingcapital-%]  mean  5year	|
|	93	|	mean	|	7year	|	[Workingcapital-%]  mean  7year	|
|	93	|	mean	|	10year	|	[Workingcapital-%]  mean  10year	|
|	93	|	mean	|	3year	|	[Workingcapital-%]  mean  3year	|
|	93	|	mean	|	1year	|	[Workingcapital-%]  mean  1year	|
|	93	|	cagr	|	15year	|	[Workingcapital-%]  cagr  15year	|
|	93	|	cagr	|	5year	|	[Workingcapital-%]  cagr  5year	|
|	93	|	cagr	|	7year	|	[Workingcapital-%]  cagr  7year	|
|	93	|	cagr	|	10year	|	[Workingcapital-%]  cagr  10year	|
|	93	|	cagr	|	3year	|	[Workingcapital-%]  cagr  3year	|
|	93	|	cagr	|	1year	|	[Workingcapital-%]  cagr  1year	|
|	94	|	high	|	15year	|	[Revenue growth]  high  15year	|
|	94	|	high	|	5year	|	[Revenue growth]  high  5year	|
|	94	|	high	|	7year	|	[Revenue growth]  high  7year	|
|	94	|	high	|	10year	|	[Revenue growth]  high  10year	|
|	94	|	high	|	3year	|	[Revenue growth]  high  3year	|
|	94	|	high	|	1year	|	[Revenue growth]  high  1year	|
|	94	|	low	|	15year	|	[Revenue growth]  low  15year	|
|	94	|	low	|	5year	|	[Revenue growth]  low  5year	|
|	94	|	low	|	7year	|	[Revenue growth]  low  7year	|
|	94	|	low	|	10year	|	[Revenue growth]  low  10year	|
|	94	|	low	|	3year	|	[Revenue growth]  low  3year	|
|	94	|	low	|	1year	|	[Revenue growth]  low  1year	|
|	94	|	quarter	|	last	|	[Revenue growth]  quarter	|
|	94	|	mean	|	15year	|	[Revenue growth]  mean  15year	|
|	94	|	mean	|	5year	|	[Revenue growth]  mean  5year	|
|	94	|	mean	|	7year	|	[Revenue growth]  mean  7year	|
|	94	|	mean	|	10year	|	[Revenue growth]  mean  10year	|
|	94	|	mean	|	3year	|	[Revenue growth]  mean  3year	|
|	94	|	mean	|	1year	|	[Revenue growth]  mean  1year	|
|	94	|	cagr	|	15year	|	[Revenue growth]  cagr  15year	|
|	94	|	cagr	|	5year	|	[Revenue growth]  cagr  5year	|
|	94	|	cagr	|	7year	|	[Revenue growth]  cagr  7year	|
|	94	|	cagr	|	10year	|	[Revenue growth]  cagr  10year	|
|	94	|	cagr	|	3year	|	[Revenue growth]  cagr  3year	|
|	94	|	cagr	|	1year	|	[Revenue growth]  cagr  1year	|
|	97	|	high	|	15year	|	[Earnings growth]  high  15year	|
|	97	|	high	|	5year	|	[Earnings growth]  high  5year	|
|	97	|	high	|	7year	|	[Earnings growth]  high  7year	|
|	97	|	high	|	10year	|	[Earnings growth]  high  10year	|
|	97	|	high	|	3year	|	[Earnings growth]  high  3year	|
|	97	|	high	|	1year	|	[Earnings growth]  high  1year	|
|	97	|	low	|	15year	|	[Earnings growth]  low  15year	|
|	97	|	low	|	5year	|	[Earnings growth]  low  5year	|
|	97	|	low	|	7year	|	[Earnings growth]  low  7year	|
|	97	|	low	|	10year	|	[Earnings growth]  low  10year	|
|	97	|	low	|	3year	|	[Earnings growth]  low  3year	|
|	97	|	low	|	1year	|	[Earnings growth]  low  1year	|
|	97	|	quarter	|	last	|	[Earnings growth]  quarter	|
|	97	|	mean	|	15year	|	[Earnings growth]  mean  15year	|
|	97	|	mean	|	5year	|	[Earnings growth]  mean  5year	|
|	97	|	mean	|	7year	|	[Earnings growth]  mean  7year	|
|	97	|	mean	|	10year	|	[Earnings growth]  mean  10year	|
|	97	|	mean	|	3year	|	[Earnings growth]  mean  3year	|
|	97	|	mean	|	1year	|	[Earnings growth]  mean  1year	|
|	97	|	cagr	|	15year	|	[Earnings growth]  cagr  15year	|
|	97	|	cagr	|	5year	|	[Earnings growth]  cagr  5year	|
|	97	|	cagr	|	7year	|	[Earnings growth]  cagr  7year	|
|	97	|	cagr	|	10year	|	[Earnings growth]  cagr  10year	|
|	97	|	cagr	|	3year	|	[Earnings growth]  cagr  3year	|
|	97	|	cagr	|	1year	|	[Earnings growth]  cagr  1year	|
|	98	|	high	|	15year	|	[Dividend growth]  high  15year	|
|	98	|	high	|	5year	|	[Dividend growth]  high  5year	|
|	98	|	high	|	7year	|	[Dividend growth]  high  7year	|
|	98	|	high	|	10year	|	[Dividend growth]  high  10year	|
|	98	|	high	|	3year	|	[Dividend growth]  high  3year	|
|	98	|	high	|	1year	|	[Dividend growth]  high  1year	|
|	98	|	low	|	15year	|	[Dividend growth]  low  15year	|
|	98	|	low	|	5year	|	[Dividend growth]  low  5year	|
|	98	|	low	|	7year	|	[Dividend growth]  low  7year	|
|	98	|	low	|	10year	|	[Dividend growth]  low  10year	|
|	98	|	low	|	3year	|	[Dividend growth]  low  3year	|
|	98	|	low	|	1year	|	[Dividend growth]  low  1year	|
|	98	|	cagr	|	15year	|	[Dividend growth]  cagr  15year	|
|	98	|	cagr	|	5year	|	[Dividend growth]  cagr  5year	|
|	98	|	cagr	|	7year	|	[Dividend growth]  cagr  7year	|
|	98	|	cagr	|	10year	|	[Dividend growth]  cagr  10year	|
|	98	|	cagr	|	3year	|	[Dividend growth]  cagr  3year	|
|	98	|	cagr	|	1year	|	[Dividend growth]  cagr  1year	|
|	99	|	high	|	15year	|	[Book Value growth]  high  15year	|
|	99	|	high	|	5year	|	[Book Value growth]  high  5year	|
|	99	|	high	|	7year	|	[Book Value growth]  high  7year	|
|	99	|	high	|	10year	|	[Book Value growth]  high  10year	|
|	99	|	high	|	3year	|	[Book Value growth]  high  3year	|
|	99	|	high	|	1year	|	[Book Value growth]  high  1year	|
|	99	|	low	|	15year	|	[Book Value growth]  low  15year	|
|	99	|	low	|	5year	|	[Book Value growth]  low  5year	|
|	99	|	low	|	7year	|	[Book Value growth]  low  7year	|
|	99	|	low	|	10year	|	[Book Value growth]  low  10year	|
|	99	|	low	|	3year	|	[Book Value growth]  low  3year	|
|	99	|	low	|	1year	|	[Book Value growth]  low  1year	|
|	99	|	quarter	|	last	|	[Book Value growth]  quarter	|
|	99	|	mean	|	15year	|	[Book Value growth]  mean  15year	|
|	99	|	mean	|	5year	|	[Book Value growth]  mean  5year	|
|	99	|	mean	|	7year	|	[Book Value growth]  mean  7year	|
|	99	|	mean	|	10year	|	[Book Value growth]  mean  10year	|
|	99	|	mean	|	3year	|	[Book Value growth]  mean  3year	|
|	99	|	mean	|	1year	|	[Book Value growth]  mean  1year	|
|	99	|	cagr	|	15year	|	[Book Value growth]  cagr  15year	|
|	99	|	cagr	|	5year	|	[Book Value growth]  cagr  5year	|
|	99	|	cagr	|	7year	|	[Book Value growth]  cagr  7year	|
|	99	|	cagr	|	10year	|	[Book Value growth]  cagr  10year	|
|	99	|	cagr	|	3year	|	[Book Value growth]  cagr  3year	|
|	99	|	cagr	|	1year	|	[Book Value growth]  cagr  1year	|




