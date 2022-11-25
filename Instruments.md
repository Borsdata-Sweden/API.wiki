# Overview
Normally we think of an Instrument as a Company.
But Instrument can also be a Index or a Preference stock.
> https://en.wikipedia.org/wiki/Financial_instrument


# Instrument API Model
Instrument value is found on InstrumentV1 Model.  


| Id | Name             |
|----|------------------|
| 0  | Stocks           |
| 1  | Pref             |
| 2  | NordicIndex      |
| 3  | Stocks2          |
| 4  | Sector           |
| 5  | Industry         |
| 6  | Currency         |
| 7  | Commodity        |
| 8  | SPAC             |
| 9  | ADR              |
| 10 | Unit             |
| 11 | GlobalIndex      |
| 12 | Cryptocurrencies |
| 13 | NordicOtherIndex |

 


# Instrument Relations
One Instrument is connected to a Country, Sector, Market and Branch.  
You need to handle the relations.  

The relation is not static.  
One Instrument can be updated with a new Sector or Market.  







