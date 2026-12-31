Title: Support field names that are also defined by sympy
Repository: zwicker-group/py-pde, into master
Branch: fix/evaluate-field-names

---

`evaluate` parses field names like `I`, `S`, `N`, `E` or `beta` as the objects that sympy defines under these names. Most of them raise an error that is hard to understand, for example "unsupported operand type(s) for +: 'SingletonRegistry' and 'One'" for `S`. The names `I` and `E` are worse, because they give a wrong result without an error:

```python
import pde
from pde.tools.expressions import evaluate

field = pde.ScalarField(pde.UnitGrid([8]), 3)
result = evaluate("I + 1", {"I": field})
print(result.data[0])  # (1+1j) instead of 4.0
```

`PDE` already handles these names, so an epidemic model with the fields `S` and `I` can be simulated, but `evaluate` can't be used on its result. `dispersion_relation_scalar`, `dispersion_matrix` and the `linearize_*` functions have the same problem if the expression is a string.

All of them now declare the names of the fields when they parse an expression, as `PDE` does.

The new tests fail without the change for all names except `u`.

Assisted by Claude Code
