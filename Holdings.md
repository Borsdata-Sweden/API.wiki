# Holdings

> Only for Pro+ members
> Holdings only have data for Nordic companies

API have three calls to get Holdings data.

* /holdings/insider
* /holdings/shorts
* /holdings/buyback

## Insider
Call instruments to get a list of all Insiders for last 10years.  
/v1/holdings/insider?authKey=KEY&instList=97,3,6

## Shorts
Get list of Shorts data for all Instruments.
One row per instrument.  
Not all Instruments has Shorts data. 
/v1/holdings/shorts?authKey=KEY

## Buyback
/v1/holdings/buyback?authKey={{KEY}}&instList=2,3,6,7,8,
 
