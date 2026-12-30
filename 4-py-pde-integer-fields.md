Title: Return float results when differential operators act on integer fields
Repository: zwicker-group/py-pde, into master
Branch: fix/operators-integer-fields

---

Fields can have an integer or boolean `dtype`. The result of a differential operator then has the same type, so its fractions are cut off without a warning:

```python
import pde

field = pde.ScalarField(pde.UnitGrid([5]), [1, 2, 4, 9, 3], dtype=int)
field.gradient({"derivative": 0}).data
# before: [[0 1 3 0 -3]]
# now:    [[0.5 1.5 3.5 -0.5 -3. ]]
```

Boundary values are cut off, too. `field.laplace({"value": 0.75})` used 0 and -1 at the virtual points outside of the grid, instead of 0.5 and -1.5.

`apply_operator` now converts integer and boolean data to `float` before it sets the boundary conditions, and the result is a `float` field. The original field keeps its type. Fields with a float or complex type are not affected.

If `out` is given, the result is calculated as `float` and then converted to the type of that field. So an integer `out` still gets values without fractions, as before. With the numba backend, a `float` or `complex` field works as `out` now. This raised a `TypingError` before, because numba needs the same type for the input and the output.

With `bc=None`, the values at the virtual points are used as they are.

One new test compares `laplace`, `gradient` and `gradient_squared` for `bool`, `uint8` and `int` fields with the results of `float` fields. The other one uses `int`, `float32`, `float` and `complex` fields as `out`, with the numba and scipy backends. Both fail without the change.

Assisted by Claude Code
