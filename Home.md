This is where I enumerate the functions of my magic object `S`.

# `S`.SymPy
A static class, contains functions that hook into the SymPy symbolic mathematics library. Handles bidirectional communication between SymPy and SAGE.


# `S`.LaTeX
Another static class, contains functions to parse LaTeX strings, very beta. The eventual goal is to handle `LaTeX ==> SAGEmath` for easy cut-and-paste workflows.


# `S`.forms(_expression_)
Compute, in an exploding tree all possible alternative forms of `expression` uses all modifiers that I know in both SAGE and SymPy. Some modifiers are not safe. It is up to the user to judge the forms.
```python
>>> S.forms(sqrt((x+1)*(x-1) + 1))
[x, sqrt(x^2), sqrt((x + 1)*(x - 1) + 1)]
>>> S.forms(sin(acos(x)))
[sqrt(-x^2 + 1), sqrt(-(x + 1)*(x - 1)), sqrt(x + 1)*sqrt(-x + 1)]
```

# `S`(expression)
Find the simplest representation of `expression` judged by string length. Uses `S.forms`.
```python
>>> S.forms(sin(acos(x)))
sqrt(-x^2 + 1)
```

# `S`(_x_, [_from1_ == _to1_, _from2_ == _to2_ ... ])
Substitute all occurrences of `from_` to `to_` in expression `x`. Substitution is smart, handling equivalent expressions.
```python
>>> S(sqrt((x+1)^2), [x+1 == y^2])
sqrt(y^4)
```