LogAggregator is a small .NET library that allows you to aggregate your repeating log outputs (those you usually put in debug level) and generates useful statistics about the data. 
The library works with log4net although can be easily ported to work with any other provides such as NLog. 
It does not open any threads but it does use _lock_ object.

**Typical usage scenario:**
Scenario #1

***
You have a Cache mechanism that you implemented in your web site. You want to know how efficient is your cache and the best metric for this is Hit/Miss rate.
One option is to have Debug level print to file that you can look and see how many times it was hit or missed. Number of drawbacks: in production environment it would not be recommended to put low Log treshhold as it might affect performance and problem number two is that highly like that number of log entries would be high and it basically make them unusable.
Log Aggregator offers you a very simple solution. Each time you want to log eather Hit or Miss call LogAggregator _LogData _ method and it will record and keep track of number of occurrences of the value i.e 'Cache Hit' and at the time it reaches treshhold it will write to log4net interface you passed a summary of the Cache hits/misses entries passed.
Example report given (treshhold of 1000 entries) would be:

Cache ------------------------------------
Cache Hit      400 (40%)
Cache Miss     600 (60%)





## Installation

Nuget package installation:

_Install-Package **LogAggregator**_