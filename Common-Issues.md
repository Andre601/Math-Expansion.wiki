Here are some common issues people may have.

Feel free to suggest additions to this wiki on [my Discord Server](https://discord.gg/6dazXp6)

## I get a `UnsupportedClassVersionError`

This error usually appears when you're running a unsupported Java version (Usually Java 8).  
The Math-Expansion requires at least Java 11 to be used. This is due to its dependency on EvalEx, which mentions this version as the absolute minimum to be used.

## Invalid Placeholders

### `'%math_<text>_%' is not an allowed placeholder syntax.`

You used the `%math_[decimals]:[rounding]_<expression>%` placeholder without an actual `<expression>` or any placeholders in said expression returned empty Strings. This is not allowed for obvious reasons.

### `x is not a valid Math expression`

This error is given whenever EvalEx is unable to evaluate a provided Math Expression.  
The reasons for the invalid expressions can be many, but here are some common ones:

- Placeholders that aren't parsed (i.e. missing expansion)
- Incomplete Math expressions such as `1+2+`
- Math expressions containing anything but numbers (Exception being special words for things like square root)

You have to check the Math expression mentioned and see what a possible issue could be.

### `x is not a valid integer number`

The value provided in a placeholder for the decimal points is not a valid number. If you used a Placeholder from PAPI make sure you have the expansion installed and enabled and that the placeholder actually parses to a whole number.