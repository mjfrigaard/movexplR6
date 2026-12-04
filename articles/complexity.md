# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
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

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File            | Code | Comments | Complexity | DRYness |
|:----------------|-----:|---------:|-----------:|--------:|
| MovieData.R     |  121 |       38 |         12 |    0.79 |
| mod_plot.R      |   42 |       19 |          2 |    0.80 |
| mod_filters.R   |   67 |       18 |          0 |    0.77 |
| movies_server.R |   26 |       18 |          0 |    0.82 |
| movies_ui.R     |   10 |       16 |          0 |    0.85 |
| utils.R         |    8 |        5 |          0 |    0.92 |
| launch_app.R    |    7 |       18 |          0 |    0.80 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `movies_server`
- `movies_ui`
- `launch_app`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with `testServer()` under a different name. Use
`covr::package_coverage()` to measure line coverage.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
