Title: Fix the order of fields and the constants in the spectral Jacobian
Repository: zwicker-group/py-pde, into master
Branch: fix/dispersion-state-order

---

`PDE._jacobian_spectral` accepts the homogeneous state as a dictionary. The columns of the matrix follow the order of this dictionary, but the rows follow the order of the equations. If the orders differ, the growth rates are wrong, and a stable state can look unstable:

```python
import pde

eq = pde.PDE({"a": "2*laplace(a) - a + 3*b", "b": "laplace(b) - 5*b + a"})
for state in [{"a": 0, "b": 0}, {"b": 0, "a": 0}]:
    qs, rates = eq._dispersion_relation(state, qs=[1])
    print(rates.real)
# [[-2.20871215 -6.79128785]]
# [[ 6.35889894 -2.35889894]]   <- should be the same
```

The state is now sorted in the order of the equations. A dictionary with missing or unknown fields raises a `ValueError`.

I also noticed that constants of the PDE are not replaced by their values, so `_dispersion_relation` raises a `TypeError` for `PDE({"a": "k * laplace(a) - a"}, consts={"k": 2})`. Numerical constants are now inserted together with the time. Constants that are arrays or fields still aren't supported here.

There is a new test for each of the two problems.

Assisted by Claude Code
