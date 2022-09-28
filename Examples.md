This page shows different examples of what you can do with the expansion.

## Content
- [Syntax](#syntax)
- [Basic Expressions](#basic-expressions)
  - [Addition](#addition)
  - [Subtraction](#subtraction)
  - [Multiplication](#multiplication)
  - [Division](#division)
  - [Brackets](#brackets)
- [Advanced Expressions](#advanced-expressions)
  - [Square root](#square-root)
  - [Remainder](#remainder)
  - [Power](#power)

----

## Syntax
The examples are always in the same Syntax, shown below in markdown:

````md
### :title
> **Order:** :order  
> **Syntax:** :syntax

:description

```yaml
:example1 # <result>
:example2 # <result>
```
````

#### `:title`
The name this type has. E.g: Addition.

#### `:order`
The type of order this is.  
Can either be `Lose` (Order doesn't influence the result) or `Strict` (Order does influence the result).

#### `:syntax`
The expression syntax.

Letters such as `n1`, `n2`, etc. are used to indicate numbers and to also be referenced in the [description](#description).

#### `:description`
A small description of the expression.

#### `:example1`
First example with basic numbers.

#### `:example2`
The second example with the `{server_online}` placeholder.  
For the sake of simplicity does the placeholder always return 3 in the examples.

----

## Basic Expressions
Basic math expressions you should already know from school.

### Addition
> **Order:** `Lose`  
> **Syntax:** `n1+n2`

Adds `n1` to `n2`.

```yaml
%math_1+2%               # 3
%math_1+{server_online}% # 4
```

### Subtraction
> **Order:** `Strict`  
> **Syntax:** `n1-n2`

Removes `n1` from `n2`.

```yaml
%math_3-1%               # 2
%math_3-{server_online}% # 0
```

### Multiplication
> **Order:** `Lose`  
> **Syntax:** `n1*n2`

Multiplies `n1` by `n2`.

```yaml
%math_1*2%               # 2
%math_1*{server_online}% # 3
```

### Division
> **Order:** `Strict`  
> **Syntax:** `n1/n2`

Divides `n1` by `n2`.

```yaml
%math_1/2%               # 0.5
%math_1/{server_online}% # 0.333...
```

### Brackets
> **Order:** `Strict`  
> **Syntax:** `(n1+n2)-n3`

Brackets themself don't change the result but can be used to prioritize specific expressions before others.

By common logic are multiplication and divisions done before addition and subtraction.  
Putting brackets around the addition/subtraction however will prioritize it, meaning it's done before other calculations.

Brackets are handled from most nested to less nested, meaning that in an expression such as `((n1-n2)+n3)*n4` will `n1-n2` be evaluated first before the result is then added to `n3` and finally multiplied by `n4`.

```yaml
%math_2*(5+2)%               # 14 (Would be 12 with 2*5+2)
%math_2*(5+{server_online})% # 16 (Would be 13 with 2*5+{server_online})
```

----

## Advanced Expressions
Below are some more enhanced/unique features offered by the expansion.  
Note that any text displayed is case-sensitive.

### Square root
> **Order:** `Strict`  
> **Syntax:** `SQRT(n1)`

Returns the square root of `n1`.  
This is equal to $\sqrt{n1}$

```yaml
%math_SQRT(4)%               # 2
%math_SQRT({server_online})% # 1.732 (Result roundet)
```

### Remainder
> **Order:** `Strict`  
> **Syntax:** `n1[prc]n2`

Gets the remainder of `n1` by basically subtracting `n2` as many times as possible and then returning what is left of `n1`.  
Since PlaceholderAPI uses the `%` symbol to parse placeholders can we not use that in our expression, which is why the Math Expansion offers a `[prc]` placeholder instead, which gets replaced with a `%` symbol before the expression is evaluated.

$n1%{n2}$

```yaml
%math_22[prc]4%               # 2
%math_22[prc]{server_online}% # 1
```

### Power
> **Order:** `Strict`  
> **Syntax:** `n1^n2`

Multiplies `n1` by itself `n2` times.  
This is equal to $n1^{n2}$

```yaml
%math_5^4%               # 625
%math_5^{server_online}% # 125
```