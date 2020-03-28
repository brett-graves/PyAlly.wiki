#### Create a Watchlist
Returns a list of all of the accounts' watchlists. Notice that `symbols=[]` is also valid, no symbols need to be added upon creation.
```python
a.new_watchlist(
    name='test',
    symbols=['tsla','gld']
)
# outputs
[
    "test"
]
```

#### Add Symbols
Adds any number of symbols to an existing watchlist:
```python
a.add_symbol(
    name='test',
    symbols=['spy','ko']
)
# outputs
[
    "test"
]
```

#### View Symbols
To view the symbols in an existing watchlist:
```python
a.watchlist(
    name='test'
)
# outputs
[
    "GLD",
    "KO",
    "SPY",
    "TSLA"
]
```

#### Delete a Symbol
Delete a single symbol from an existing watchlist:
```python
a.delete_symbol(
    name='test',
    symbol='ko'
)
# outputs
[
    "test"
]
```

#### Delete a Watchlist
Destroy an existing watchlist:
```python
a.delete_watchlist(
    name='test'
)
# outputs
[]
```