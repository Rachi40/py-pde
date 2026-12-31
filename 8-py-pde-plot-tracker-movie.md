Title: Hide plots in `PlotTracker` when a `Movie` instance is given
Repository: zwicker-group/py-pde, into master
Branch: fix/plot-tracker-movie

---

According to its documentation, `PlotTracker` only shows the plots by default if neither `output_file` nor `movie` is set. This works if `movie` is a file name, but with an instance of `Movie` the plots are shown:

```python
movie = Movie("movie.mp4", framerate=15)
PlotTracker(movie="movie.mp4").show  # False
PlotTracker(movie=movie).show        # True
```

So the example in the docstring, which sets the framerate this way, opens a window during the simulation. For the same reason, `max_fps` also skips frames of the movie in this case, for example with the default value of `LivePlotTracker`.

`PlotTracker` now treats both kinds of `movie` the same way. `show=True` still shows the plots.

The new test checks the default and that all frames are added to the movie.

Assisted by Claude Code
