Math expansion supports different placeholders either provided by itself or other expansions.

## `[prc]`
The `[prc]` is used as a replacement for the `%` character.  
The `%` character is used to get the remainder of an expression, but due to how PlaceholderAPI handles placeholders can you not use it inside the math placeholder, or it would break.

The `[prc]` will be replaced with `%` before any evaluation happens.

## Any PlaceholderAPI placeholders
You can use any placeholder from PlaceholderAPI that returns a number. But due to limitations mentioned in the section above will you need to use `{placeholder}` instead of `%placeholder%`.