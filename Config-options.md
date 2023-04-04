Math-Expansion adds settings to the config.yml of PlaceholderAPI.

The default setup would look like this:  
```yaml
expansions:
  math:
    Decimals: 3             # Since 1.4.0. Older versions had 'Precision'
    Rounding: 'half-up'     # Since 1.2.0
    Debug: false            # Since 1.0.4. Versions prior to 1.2.0 have 'off'
    Disable-Warnings: false # Since 2.0.1
```

## Content

- [Decimals](#decimals)
- [Rounding](#rounding)
- [Debug](#debug)
- [Disable-Warnings](#disable-warnings)

## Decimals
This option sets how exact the expansion should return the number.  
Note that the returned number will ALWAYS have the specified amount of decimals.

As an example, a Precision of `3` will return `2.3` like `2.300`.

----

## Rounding
The Rounding option allows you to define how the expansion should round a number, if the returned amount of decimals is larger than what the [Precision](#precision) option allows.

The default setting is [half-up](#half-up).

### `up`
Always rounds the number away from 0 unless it already is 0.  
Positive numbers go up towards positive infinity and negative numbers go down towards negative infinity.

**Examples**:  
```
 5.5 ->  6
 2.5 ->  3
 1.6 ->  2
 1.1 ->  2
 1.0 ->  1
-1.0 -> -1
-1.1 -> -2
-1.6 -> -2
-2.5 -> -3
-5.5 -> -5
```

### `down`
Always rounds the number closer to 0 unless it already is 0.  
Positive numbers are rounded down towards 0 and negative numbers are rounded up towards 0.

**Examples**:  
```
 5.5 ->  5
 2.5 ->  2
 1.6 ->  1
 1.1 ->  1
 1.0 ->  1
-1.0 -> -1
-1.1 -> -1
-1.6 -> -1
-2.5 -> -2
-5.5 -> -5
```

### `ceiling`
Always rounds the number towards positive infinity even if it is a negative number.  
If the number is 0, will it not be rounded.

**Examples**:  
```
 5.5 ->  6
 2.5 ->  3
 1.6 ->  2
 1.1 ->  2
 1.0 ->  1
-1.0 -> -1
-1.1 -> -1
-1.6 -> -1
-2.5 -> -2
-5.5 -> -5
```

### `floor`
Always rounds the number towards negative infinity even if the number is positive.  
If the number is 0 will it not be rounded.

**Examples**:  
```
 5.5 ->  5
 2.5 ->  2
 1.6 ->  1
 1.1 ->  1
 1.0 ->  1
-1.0 -> -1
-1.1 -> -2
-1.6 -> -2
-2.5 -> -3
-5.5 -> -6
```

### `half-up`
Rounds up if the number is greater or equal to 5 and will otherwise round down. If the number is equidistant to its neighbours will it default to rounding up.  
This is the rounding behaviour that is commonly taught in school.

**Examples**:  
```
 5.5 ->  6
 2.5 ->  3
 1.6 ->  2
 1.1 ->  1
 1.0 ->  1
-1.0 -> -1
-1.1 -> -1
-1.6 -> -2
-2.5 -> -3
-5.5 -> -6
```

### `half-down`
Same as [half-up](#half-up) in behaviour, but defaults to rounding down if the number is equidistant to its neighbours.

**Examples**:  
```
 5.5 ->  5
 2.5 ->  2
 1.6 ->  2
 1.1 ->  1
 1.0 ->  1
-1.0 -> -1
-1.1 -> -1
-1.6 -> -2
-2.5 -> -2
-5.5 -> -5
```

### `half-even`
Same as [half-up](#half-up) in behaviour, but defaults to rounding towards the nearest even number, if the number is equidistant to its neighbours.

**Examples**:  
```
 5.5 ->  6
 2.5 ->  2
 1.6 ->  2
 1.1 ->  1
 1.0 ->  1
-1.0 -> -1
-1.1 -> -1
-1.6 -> -2
-2.5 -> -2
-5.5 -> -6
```

----

## Debug
The Debug option, when enabled, will print Stacktraces in the console, when the evaluation of an expression wasn't possible.  
It's recommended to only enable this if you know what you do or got told to enable it by the Expansion Developer.

----

## Disable-Warnings
When set to true, disables all warnings looking something like this:
```
[00:00:00 WARN]: [PlaceholderAPI] [math] Invalid Placeholder detected!
[00:00:00 WARN]: [PlaceholderAPI] [math] Placeholder: %math_1-%
[00:00:00 WARN]: [PlaceholderAPI] [math] Cause: '1-' is not a valid Math Expression
```
It is recommended to **not** disable this option as it would otherwise make it more difficult to detect and find wrongly formatted placeholders.