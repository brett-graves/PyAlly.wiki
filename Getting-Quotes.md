#### Live Quotes
To get live quotes for a basket of securities, use this command.
This allows streaming of up to 240 symbols 
```python
#    Get quote:
#        Go to
#            https://www.ally.com/api/invest/documentation/market-ext-quotes-get-post/
#        to see available fields options
#        [defaults to all fields available]
quote = a.get_quote(
    symbols="spy,ALLY",
    fields="ask,bid,vol"
)
```

