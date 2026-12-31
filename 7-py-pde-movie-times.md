Title: Store the correct start time in movie storages
Repository: zwicker-group/py-pde, into master
Branch: fix/movie-storage-times

---

`MovieStorage` calculates the times from the start time and the interval. The start time is only known if the interrupts define one, otherwise it is assumed to be 0. So the times are wrong for simulations that start later:

```python
import pde

field = pde.ScalarField.random_uniform(pde.UnitGrid([8, 8]))
storage = pde.MovieStorage("movie.avi")
pde.DiffusionPDE().solve(field, t_range=(5, 8), dt=0.1, tracker=storage.tracker(1))
print(pde.MovieStorage("movie.avi").times)  # [0. 1. 2. 3.] instead of [5. 6. 7. 8.]
```

The metadata is written to the file together with the first frame, so the time of this frame can still be stored as the start time.

Two related changes:

- With `write_times=True`, the instance that wrote the movie also returned the calculated times. It now reads the times it has written, like an instance that opens the file later.
- `tracker` suggests `write_times=True` for interrupts that aren't equidistant, but not for `LogarithmicInterrupts` and `RealtimeInterrupts`, since they are subclasses of `ConstantInterrupts`. It does now.

`test_unequal_spaced_times` expected times that start at 0, although the first frame is from `t=0.5`, so I changed the expected values. The new tests cover the cases above.

Assisted by Claude Code
