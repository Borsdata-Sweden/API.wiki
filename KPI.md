# Overview
You can access KPIs in different ways.  
* 1. Screener list. One Kpi returned as a list for all Instruments.   
https://github.com/Borsdata-Sweden/API/wiki/KPI-Screener

* 2. Historical values. A list of historical values for one Kpi.   
https://github.com/Borsdata-Sweden/API/wiki/KPI-History

# When is Kpis updated?
Normaly the Kpis is recalculated after the market is closed.  
First we read the new end-day stockprices and then we can calc Kpis.  
All calculations for Nordic market is normaly done at 20:00 Utc time.

# Screener Kpis
We has alot of different Kpis.  
In the screener we built in a API button that give you the exact API url to use to get a specific KPI.
![ScreenerApiWindow](https://borsdata.blob.core.windows.net/images/api/ScreenerApiWindow.jpg)

[More details and a list of all screener Kpis](https://github.com/Borsdata-Sweden/API/wiki/KPI-Screener)

# Historical Kpis
Unfortunately we dont have historical values for all Kpis, we show in the Screener.  
Only a subset of all Kpis has historical values.  
[You find the historical Kpis here](https://github.com/Borsdata-Sweden/API/wiki/KPI-History)


