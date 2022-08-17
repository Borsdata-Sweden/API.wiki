# API Array calls

To reduce number of API calls you can pass a list (Array) of instruments to following functions.  
instList (instrument list) is comma separated and can have max 50 instruments. It will be croped if more.

## Historical stockprices
[URL]/v1/instruments/stockprices?authKey=[KEY]&instList=7,97

## All Reports
[URL]/v1/instruments/reports?authKey=[KEY]&instList=2,3,6

## Historical Kpis
[URL]/v1/Instruments/kpis/7/r12/mean/history?authKey=[KEY]&instList=2,3,6,7





