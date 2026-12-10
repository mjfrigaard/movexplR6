# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [`scc`](https://github.com/boyter/scc), then
checks which functions are named in `tests/`.

``` r

report <- glockr::glockr_report("..")
report
#> <glockr_report> movexplR6 (R app-pkg)
#> Source:     7 files, 281 SLOC, 47% comments
#> Tests:      test:code 0.86, 3/8 functions never named in tests
#> Complexity: 5 per 100 SLOC; top 20% of files hold 100%
#> Hotspot:    MovieData.R (12)
#> DRYness:    0.8
#> Untested:   movies_ui, movies_server, launch_app
#> Flags:      untested functions
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value              | Flag when        |
|:-------------------------|:-------------------|:-----------------|
| Source files             | 7                  |                  |
| Source lines of code     | 281                |                  |
| Comment %                | 47                 | \< 15            |
| Test:Code                | 0.86               | \< 0.5           |
| Untested functions       | 3/8                | \> 30%           |
| Complexity per 100 SLOC  | 5                  |                  |
| Top 20% complexity share | 100%               |                  |
| Most complex file        | `MovieData.R` (12) | complexity \> 60 |
| Files over 300 SLOC      | 0                  | \> 0             |
| DRYness                  | 0.8                | \< 0.6           |

Flags: untested functions.

## Most complex files

The table below lists the source files from the highest cyclomatic
complexity (the number of independent paths through the code) to the
lowest. `MovieData.R` sits near the top because it holds the `MovieData`
R6 class, whose [`filter()`](https://rdrr.io/r/stats/filter.html) method
branches on each optional filter (genre, director, and cast) and wraps
the database calls in
[`tryCatch()`](https://rdrr.io/r/base/conditions.html).

| File            | Code | Comments | Complexity | Complexity per 100 lines | DRYness |
|:----------------|-----:|---------:|-----------:|-------------------------:|--------:|
| MovieData.R     |  121 |       38 |         12 |                      9.9 |    0.79 |
| mod_plot.R      |   42 |       19 |          2 |                      4.8 |    0.80 |
| mod_filters.R   |   67 |       18 |          0 |                      0.0 |    0.77 |
| movies_server.R |   26 |       18 |          0 |                      0.0 |    0.82 |
| movies_ui.R     |   10 |       16 |          0 |                      0.0 |    0.85 |
| utils.R         |    8 |        5 |          0 |                      0.0 |    0.92 |
| launch_app.R    |    7 |       18 |          0 |                      0.0 |    0.80 |

## Untested functions

Any function whose name never appears in a file under `tests/` is listed
below.

- `movies_ui`
- `movies_server`
- `launch_app`

This list comes from a name match, not line coverage. See
[`vignette("code-health")`](https://mjfrigaard.github.io/movexplR6/articles/code-health.md)
for line coverage with `covr`.

## Reproducing the report

To run the report yourself, install `glockr` from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

`glockr` needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
