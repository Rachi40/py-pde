Title: Weight radial averages of `CylindricalSymGrid.get_line_data` by volume
Repository: zwicker-group/py-pde, into master
Branch: fix/cylindrical-line-projection

---

`get_line_data(extract="project_z")` returns the radial average of a field on a cylindrical grid. It uses the plain mean over the radial support points, although the outer cells are larger. `ScalarField.project` weights the cells by their volume, so the two averages differ:

```python
import pde

grid = pde.CylindricalSymGrid(3, (0, 2), [32, 4])
field = pde.ScalarField.from_expression(grid, "r**2")
field.get_line_data(extract="project_z")["data_y"][0]  # 3.0 for each z
field.project("r", method="average").data              # 4.5 for each z
```

The average of `r**2` over a disk with radius 3 is 4.5. Line plots with `extract="project_z"` show the same wrong values.

The average is now weighted by the volume of the cells. `project_r` averages along the axis, where all cells have the same size, so it does not change.

The new test compares both projections with `ScalarField.project`, for a full and a hollow cylinder. It fails without the change.

Assisted by Claude Code
