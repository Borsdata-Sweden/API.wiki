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

> Add list



