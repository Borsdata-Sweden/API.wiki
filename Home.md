# Welcome to the API wiki!

As always this wiki will be work in progress.  

## API KEY
If you dont have an API KEY you need to Apply for it on [Börsdata MyPage.](https://borsdata.se/en/mypage/direct)  
Only Pro Members in Nordic Country can Apply for API Key.  
 
If you have an API Key and lose the Pro Membership you will be given a new API Key when you restart the Pro membership. Then Please check your accounts MyPage to see the new API Key.   

## Domain URL
We only show [URL] in wiki to avoid full links to API.  
The API [URL] is https://apiservice.borsdata.se/




## Data included in the API

**The following data is included in the API**
- Nordic companies (Sweden, Norway, Denmark, Finland).
- Stock quotes End-Day - Max 10-year history
- Company Data
- Report data - Max 10 reports
- Key figures

**The following data is not included in the API**
- Global companies are not included in the API.
- Estimate data is not included in the API.
- Intraday is not included in the API.

## Code samples
We created a [C# client](https://github.com/Borsdata-Sweden/API-CSharp-Client) for you to get a quick start.  
If you like code in other program languges you can [use swagger to generate the client code](https://github.com/Borsdata-Sweden/API/wiki/How-to-create-client-code-with-Swagger).

## Rate Limits
The API is rate limited to 2 calls pr.second.   
You will recieve a 429 when exceding the rate limit. 

## Day Limit
We dont have any max limit per day in the API.  
But we want you to stay below 10000 calls/day.  
If you need to make more calls once in a while it's ok, but not every day.  


## DateTime
All time is given in ISO-8601 UTC
> Sample: 2012-04-23T18:25:43.511Z


## Best practice
Börsdata update Stockprices and KPIs once a day.
The API only support end-day stockprice that Börsdata recieves when the market is closed. 
The stockdata and KPIs is normaly fully updated after 20:00 UTC time.
-	Only get the data for the companies you need. (Reduce our server load)
-	Call API 20:00 UTC to get today latest data. (Or you will get yesterday data)
-	Respect the Ratelimit. If you get 429, then wait before calling again.
-       Use Last Stockprice call for daily updates of stockprices.
-       If you need all reports then use All reports call.


## Issues Tracking
We use GitHub's Issues tracker for our project. Feel free to create bug reports and features requests.   
Make sure to read the documentation before asking questions - this will avoid repeated questions, leaving us more time for developing the library.   
Try keep conversation in English.


Best regards,
Börsdata Team





