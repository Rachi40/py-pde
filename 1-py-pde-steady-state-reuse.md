Title: Reset `SteadyStateTracker` when it is used again
Repository: zwicker-group/py-pde, into master
Branch: fix/steady-state-reuse

---

`SteadyStateTracker` keeps the last state of a simulation. If the same tracker is used for a second simulation, it compares the new initial state with that old state. When the second simulation continues from the result of the first one, both are the same, and the simulation stops at once:

```python
import pde

grid = pde.UnitGrid([64], periodic=True)
state = pde.ScalarField.random_uniform(grid)
tracker = pde.trackers.SteadyStateTracker(interrupts=1)
for rate in [0, 0.1]:
    eq = pde.PDE({"c": f"laplace(c) + {rate} - 0.1 * c"})
    state = eq.solve(state, t_range=1000, dt=0.1, tracker=tracker)
```

The second simulation should approach `c = 1`. Instead, it ends at `t = 0` with "Reached stationary state", and `state` is still about 0. If the second simulation has a grid of another size, the comparison fails with an error.

The tracker now forgets the old state in `initialize`, as well as the best rate that the progress bar uses. In the example, the second simulation then runs until `t = 93` (with my random numbers) and ends with `c = 0.9999`.

The new test covers both cases, and it fails without the change.

Assisted by Claude Code
