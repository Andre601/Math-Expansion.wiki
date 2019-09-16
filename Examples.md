This page lists some common, but also some more advanced examples.  
There's always an example with just numbers and one using the placeholder `%server_online%` which for simplicity reasons will always return 3 in our case.

## Basic
### Addition (+)
Adds multiple numbers together.  
The order of the numbers doesn't matter.

**Without placeholders**: `1+2` = 3  
**With placeholders**: `1+{server_online}` = 4

### Subtraction (-)
Removes x numbers from y.  
The order **does** matter as f.e. 1-3 gives -2 while 3-1 gives 2.

**Without placeholders**: `3-1` = 2  
**With placeholders**: `3+{server_online}` = 0

### Multiplication (*)
Multiplies x with y.  
Order doesn't matter.

**Without placeholders**: `1*2` = 2  
**With placeholders**: `1*{server_online}` = 3

### Division (/)
Divides x by y.
Order does matter here.

**Without placeholders**: `1/2` = 0.5  
**With placeholders**: `1/{server_online}` = 0.333...

### Brackets
Brackets are used to determine which expressions should be made first.  
Usually, does the rules prioritize multiplication and division over addition and subtraction, but by using brackets can those be prioritized.  
It starts with the most inner bracket pair and makes its way out.

**Without placeholders**: `2*(5+2)` = 14 (Only using `2*5+2` would result in 12)  
**With placeholders**: `2*(5+{server_online})` = 16 (Only using `2*5+{server_online}` would result in 13)

## Advanced
**NOTE**: All special options are case sensitive!

### Square root (SQRT)
Gets the square root of a number.

**Without placeholders**: `SQRT(4)` = 2  
**With placeholders**: `SQRT({server_online})` = 1.732 (Roundet)

### Remainder ([prc])
Gets the remainder of a number.  
Note, that we have to use `[prc]` which is a replacement for the usual `%`. This is due to how PlaceholderAPI handles placeholders.

**Without placeholders**: `28[prc]3` = 3  
**With placeholders**: `28[prc]{server_online}` = 1

### Power (^)
Multiplies x by itself, takes the result and repeats this y times (`x*x*x*x*...`).

**Without placeholders**: `5^4` = 625  
**With placeholders**: `5^{server_online}` = 125