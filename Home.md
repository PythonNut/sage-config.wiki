This is where I enumerate the capabilities of my magic object `S`. Unfortunately, this is hopelessly incomplete.

# `S`.SymPy
A static class, contains functions that hook into the SymPy symbolic mathematics library. Handles bidirectional communication between SymPy and SAGE.


# `S`.LaTeX
Another static class, contains functions to parse LaTeX strings, very beta. The eventual goal is to handle `LaTeX ==> SAGEmath` for easy cut-and-paste workflows.


# `S`.forms(_expr_ __x__)
Compute, in an exploding tree all possible alternative forms of `x` uses all modifiers that I know in both SAGE and SymPy. Some modifiers are not safe. It is up to the user to judge the forms.
```python
>>> S.forms(sqrt((x+1)*(x-1) + 1))
[x, sqrt(x^2), sqrt((x + 1)*(x - 1) + 1)]
>>> S.forms(sin(acos(x)))
[sqrt(-x^2 + 1), sqrt(-(x + 1)*(x - 1)), sqrt(x + 1)*sqrt(-x + 1)]
```

# `S`(_expr_ __x__)
Find the simplest representation of `x` judged by string length. Uses `S.forms`.
```python
>>> S(sin(acos(x)))
sqrt(-x^2 + 1)
```

# `S`(_expr_ __x__, [_expr_ __from1__ == __to1__, __from2__ == __to2__ ... ])
Substitute all occurrences of `from_` to `to_` in expression `x`. Substitution is smart, handling equivalent expressions.
```python
>>> S(sqrt((x+1)^2), [x+1 == y^2])
sqrt(y^4)
```

# `S`(_string_ __x__)
Both parses the string for LaTeX expressions and does intelligent "unit expansion" (because physics is so annoying with the default SAGE config). 
```python
>>> S("kg*m^2/s^3")
units.mass.kilogram*units.length.meter^2/units.time.second^3
```
# ~`S`
The set of primes

# `S`*(_float_ __x__)
Converts `x` to its closest rational approximation.

# `S`*(_int_ __x__)
Returns the prime factorization of __x__.

# `S`([_number_ __x1__, _number_ __x2__, [...]])
Produces a SAGE vector: `vector([x1, x2, [...]])`

# `S`([ [_number_ __x1__, _number_ __x2__, [...]] ])
Produces a Numpy array: `S([[x1, x2, [...]]])`

# `S`([ [__x1__, __x2__, [...]] ])
Produces a Numpy array: `numpy.array([x1, x2, [...]])`

# `S`([ [ __x1__, __x2__, [...]],[__x3__, __x4__, [...]],[...] ])
Produces a Numpy array: `numpy.array([[x1, x2, [...]], [x3, x4, [...]], [...]])`

# `S`([_expr_ __e1__, _expr_ __e2__, [...]])
Equivalent to `map(S, [e1, e2, [...]])`

# `S`([_expr_ __e1__, _expr_ __e2__, [...]], [_expr_ __s1__, _expr_ __s2__, [...]])
Equivalent to `map(lambda x: S(x,[s1, s2, [...]]), [e1, e2, [...]])`

# `S`(_expr_ __e__, _number_ __from__, _number_ __to__)
Compute `e(to) - e(from)`
```python
>>> S(x^2, 1, 4)
15
```

# `S`(_expr_ __e__, _number_ __from__, _number_ __to__, _expr_ __var__)
Compute `e(to) - e(from)` over variable __var__.
```python
>>> S(x^2 * y, 1, 4, x)
15*y
```