To import the library, just run
```python
import ally
```

Then, we can create an an API object a couple different ways:

If the account variables are specified as recommended above,
```python
a = ally.Ally()
```

However, variables can be passed in on instantiation. This way, no account variables need to be set

Keep in mind that this is much less secure for distributable applications, since anyone with these keys
will have access to the account with which they're associated.
```python
params = {
    'resource_owner_secret':XXXX,
    'resource_owner_key':XXXX,
    'client_secret':XXXX,
    'client_key':XXXX
}
a = ally.Ally(params)
```

The object allows 