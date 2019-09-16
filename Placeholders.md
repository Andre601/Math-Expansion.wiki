Math expansion currently has 3 placeholders in use for certain things.

## [prc]
The `[prc]` placeholder is used as a replacement for `%` which is used in calculations to get the remainder of a number.  
The reason why using this instead of the normal % is because of how PlaceholderAPI gets placeholders.

## [precision:\<number>]
This is used to limit the numbers after the `.` from the result.  
Unlike the `[prc]` placeholder does the position for this one not matter, as long as it is in between the %.  
Note that...
1. This will overwrite the precision setting in the config.yml of PlaceholderAPI and
2. will be removed BEFORE the expression is calculated. F.e. does `%math_5+[precision:1]3.2%` become `%math_5+3.2%`

## {placeholder}
You can use any placeholders of PlaceholderAPI, which return a number.  
To use a placeholder, just use `{}` instead of the usual `%` within the math placeholder.  
The reason why using `{}` and not `%` is the same as with `[prc]`