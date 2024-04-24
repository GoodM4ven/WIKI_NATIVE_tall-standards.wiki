+75% of the servers' pretty much, are [PHP](https://php.net) scripted; just saying!

# Tips

## Best Practices

- Whenever there is inheritance (extends) and constants, or static methods are to be dealt with, please use `static::` over `self::` to avoid missing the correct usage.

## Coding Style

- If long conditions are to be split spilling over the next two lines or so, make sure to have `||` or `&&` at the beginning of subsequent lines.