Title: Do not modify the input of `normalize_point`
Repository: zwicker-group/py-pde, into master
Branch: fix/normalize-point-copy

---

On grids with more than one axis, `GridBase.normalize_point` writes the result into the array it was given:

```python
import numpy as np
import pde

grid = pde.UnitGrid([4, 4], periodic=True)
points = np.array([[5.0, -1.0]])
grid.normalize_point(points)
print(points)  # [[1. 3.]] instead of [[ 5. -1.]]
```

This only happens for arrays of type `float`, because other input is converted, which makes a copy. On grids with one axis the input is not changed. So a program that keeps the original positions, for example to count how often a particle crossed the boundary, loses them without an error.

The method now always works on a copy. The new test checks grids with one and two axes, with periodic boundaries and with `reflect=True`. The cases with two axes fail without the change.

Assisted by Claude Code
