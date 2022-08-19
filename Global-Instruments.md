# API for Global Instruments

We offer Global instruments in API for our Pro+ members*.   
You get USA, Canada, France, Germany and many more markets.   
You get access to same Stocks instruments as you find in the Borsdata terminal.  
There is over 12000 instruments to analyze.  

The global data is received from several globala datavendors and prepared by Börsdata.  
Some markets is missing full instruments list because of market regulations.

(* Pro+ minimum 6 month membership)

## Limitations
* Today we cannot give Global Index, Global Currency, Global Commodity in API. 
* Because of large amount of data, the response can be slow for global calls.

## API Calls
All API calls is documented [here with swagger](https://apidoc.borsdata.se/swagger/index.html)

## Global functions
Return all global instruments   
`/v1/instruments/global?authKey=[APIKEY]`

Return last stockprice for all global instruments  
`/v1/instruments/stockprices/global/last?authKey=[APIKEY]`

Return last stockprice by date for all global instruments  
`/v1/instruments/stockprices/global/date?authKey=[APIKEY]&date=2019-02-01`

Return screener Kpi List all global instruments  
`/v1/instruments/global/kpis/2/last/latest?authKey=global`


## Shared functions
If you have Global APIKEY then you can call any function with global instrument ID and get data for this instrument.

Example to get stockprice for Apple.  
`/v1/instruments/10214/stockprices?authKey=[APIKEY]`

Example to get reports for Apple.  
`/v1/instruments/10214/reports=[APIKEY]`

## 418 - No global access
If you dont have Global access and try to get global instruments you get a 418 response.
