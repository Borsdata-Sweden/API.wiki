# Overview
Normally we think of an Instrument as a Company.
But Instrument can also be a Index or a Preference stock.
> https://en.wikipedia.org/wiki/Financial_instrument


# Instrument API Model
Instrument value is found on InstrumentV1 Model.  


| Instrument | Value |
| ------------- | ------------- |
| Stocks  | 0  |
| Pref	| 1 |
| Index	| 2 |
| Stocks2  | 3 |
| SectorIndex	| 4 |
| BranschIndex	| 5 |


# Instrument Relations
One Instrument is connected to a Country, Sector, Market and Branch.  
You need to handle the relations.  

The relation is not static.  
One Instrument can be updated with a new Sector or Market.  







