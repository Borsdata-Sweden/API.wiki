
Owner data is information about who is the biggest owner in the company.   
Owners can be other companies, funds, institutions or private individuals.
As an investor, this is interesting as the ownership says a lot about the company itself. This can have a major impact on an investment decision. Are there recognized talented owners in the company that I want to invest it long term? [Read more...](https://borsdata.se/en/info/holdings/holdings)


> Only for Pro+ members
> Holdings only have data for Nordic companies

## API have three calls to get Holdings data.

* /holdings/insider
* /holdings/shorts
* /holdings/buyback

## Insider
An insider, also known as an insider, is a person who has access to information in a company that has not been made public. [Read more...](https://borsdata.se/en/info/holdings/insider)
 
Call instruments to get a list of all Insiders for last 10years.  
   
`/v1/holdings/insider?authKey=KEY&instList=97,3,6`

## Shorts
Short selling in its traditional sense is about borrowing and selling shares you do not own in the hope of being able to buy them back cheaper at a later time and return them. [Read more...](https://borsdata.se/en/info/holdings/shorts)
 

Get list of Shorts data for all Instruments.  
One row per instrument.  

`/v1/holdings/shorts?authKey=KEY`

## Buyback
Buyback mean that a company buys back its own shares. [Read more...](https://borsdata.se/en/info/holdings/buyback)

`/v1/holdings/buyback?authKey={{KEY}}&instList=2,3,6,7,8,`
 
