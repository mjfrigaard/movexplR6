# Code health

## Tests

The tests are in two layers:

- Unit tests (`testthat`): the `axis_vars` lookup vector and the
  `MovieData` R6 class, which the tests run against the bundled
  `movies.db` SQLite database with nothing mocked (they skip when the
  database is missing)
- Module tests
  ([`shiny::testServer()`](https://rdrr.io/pkg/shiny/man/testServer.html)):
  the filters and plot modules, which check the returned reactive and
  the movie count text output

Run the tests, then measure line coverage with `covr`:

``` r

testthat::test_local("..", reporter = "summary", stop_on_failure = FALSE)
#> mod_filters: .......
#> Loading required package: shiny
#> .........
#> mod_plot: ...INFO [2026-12-10 08:03:45] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:45] Database connection established
#> INFO [2026-12-10 08:03:45] Loaded 12569 movies into memory
#> .INFO [2026-12-10 08:03:46] Database connection closed
#> INFO [2026-12-10 08:03:46] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:46] Database connection established
#> INFO [2026-12-10 08:03:46] Loaded 12569 movies into memory
#> .INFO [2026-12-10 08:03:46] Database connection closed
#> 
#> MovieData: INFO [2026-12-10 08:03:46] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:46] Database connection established
#> INFO [2026-12-10 08:03:46] Loaded 12569 movies into memory
#> ...INFO [2026-12-10 08:03:46] Database connection closed
#> INFO [2026-12-10 08:03:46] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:46] Database connection established
#> INFO [2026-12-10 08:03:46] Loaded 12569 movies into memory
#> .INFO [2026-12-10 08:03:46] Database connection closed
#> INFO [2026-12-10 08:03:46] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:46] Database connection established
#> INFO [2026-12-10 08:03:47] Loaded 12569 movies into memory
#> ...INFO [2026-12-10 08:03:47] Database connection closed
#> INFO [2026-12-10 08:03:47] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:47] Database connection established
#> INFO [2026-12-10 08:03:47] Loaded 12569 movies into memory
#> ..INFO [2026-12-10 08:03:47] Database connection closed
#> INFO [2026-12-10 08:03:47] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:47] Database connection established
#> INFO [2026-12-10 08:03:47] Loaded 12569 movies into memory
#> ..INFO [2026-12-10 08:03:47] Database connection closed
#> INFO [2026-12-10 08:03:47] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:47] Database connection established
#> INFO [2026-12-10 08:03:47] Loaded 12569 movies into memory
#> .INFO [2026-12-10 08:03:47] Database connection closed
#> INFO [2026-12-10 08:03:47] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:47] Database connection established
#> INFO [2026-12-10 08:03:47] Loaded 12569 movies into memory
#> ..INFO [2026-12-10 08:03:47] Database connection closed
#> INFO [2026-12-10 08:03:47] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:47] Database connection established
#> INFO [2026-12-10 08:03:47] Loaded 12569 movies into memory
#> ..INFO [2026-12-10 08:03:47] Database connection closed
#> INFO [2026-12-10 08:03:47] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:47] Database connection established
#> INFO [2026-12-10 08:03:48] Loaded 12569 movies into memory
#> ..INFO [2026-12-10 08:03:48] Database connection closed
#> INFO [2026-12-10 08:03:48] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:48] Database connection established
#> INFO [2026-12-10 08:03:48] Loaded 12569 movies into memory
#> .INFO [2026-12-10 08:03:48] Database connection closed
#> INFO [2026-12-10 08:03:48] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:48] Database connection established
#> INFO [2026-12-10 08:03:48] Loaded 12569 movies into memory
#> ..INFO [2026-12-10 08:03:48] Database connection closed
#> INFO [2026-12-10 08:03:48] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:48] Database connection established
#> INFO [2026-12-10 08:03:48] Loaded 12569 movies into memory
#> ..INFO [2026-12-10 08:03:48] Database connection closed
#> INFO [2026-12-10 08:03:48] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:48] Database connection established
#> INFO [2026-12-10 08:03:48] Loaded 12569 movies into memory
#> .INFO [2026-12-10 08:03:48] Database connection closed
#> INFO [2026-12-10 08:03:48] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:48] Database connection established
#> INFO [2026-12-10 08:03:48] Loaded 12569 movies into memory
#> .INFO [2026-12-10 08:03:48] Database connection closed
#> ..INFO [2026-12-10 08:03:48] Connecting to database: /home/runner/work/movexplR6/movexplR6/inst/extdata/movies.db
#> INFO [2026-12-10 08:03:48] Database connection established
#> INFO [2026-12-10 08:03:48] Loaded 12569 movies into memory
#> INFO [2026-12-10 08:03:48] Database connection closed
#> .
#> utils: .....
#> 
#> ══ DONE ════════════════════════════════════════════════════════════════════════
```

``` r

cov <- covr::package_coverage("..")
cov
#> movexplR6 Coverage: 78.98%
#> R/launch_app.R: 0.00%
#> R/movies_server.R: 0.00%
#> R/movies_ui.R: 0.00%
#> R/MovieData.R: 88.41%
#> R/mod_filters.R: 100.00%
#> R/mod_plot.R: 100.00%
```

``` r

covr::zero_coverage(cov)
#>              filename     functions line value
#> 1      R/launch_app.R    launch_app   20     0
#> 2      R/launch_app.R    launch_app   21     0
#> 3      R/launch_app.R    launch_app   22     0
#> 87      R/MovieData.R    initialize   39     0
#> 88      R/MovieData.R    initialize   40     0
#> 93      R/MovieData.R    initialize   49     0
#> 94      R/MovieData.R    initialize   50     0
#> 119     R/MovieData.R        filter  107     0
#> 123     R/MovieData.R        filter  114     0
#> 124     R/MovieData.R        filter  115     0
#> 130     R/MovieData.R    disconnect  133     0
#> 151 R/movies_server.R movies_server   20     0
#> 152 R/movies_server.R movies_server   21     0
#> 153 R/movies_server.R movies_server   23     0
#> 154 R/movies_server.R movies_server   24     0
#> 155 R/movies_server.R movies_server   25     0
#> 156 R/movies_server.R movies_server   26     0
#> 157 R/movies_server.R movies_server   27     0
#> 158 R/movies_server.R movies_server   31     0
#> 159 R/movies_server.R movies_server   33     0
#> 160 R/movies_server.R movies_server   35     0
#> 161 R/movies_server.R movies_server   36     0
#> 162 R/movies_server.R movies_server   37     0
#> 163 R/movies_server.R movies_server   38     0
#> 164 R/movies_server.R movies_server   39     0
#> 165 R/movies_server.R movies_server   40     0
#> 166 R/movies_server.R movies_server   41     0
#> 167 R/movies_server.R movies_server   42     0
#> 168 R/movies_server.R movies_server   43     0
#> 169 R/movies_server.R movies_server   44     0
#> 170 R/movies_server.R movies_server   48     0
#> 171     R/movies_ui.R     movies_ui   18     0
#> 172     R/movies_ui.R     movies_ui   19     0
#> 173     R/movies_ui.R     movies_ui   20     0
#> 174     R/movies_ui.R     movies_ui   21     0
#> 175     R/movies_ui.R     movies_ui   22     0
#> 176     R/movies_ui.R     movies_ui   24     0
```

Write the coverage as a markdown table:

``` r

cat(covr::coverage_to_markdown(cov), sep = "\n")
```

| File              | Coverage |
|:------------------|---------:|
| Total             |   78.98% |
| R/launch_app.R    |    0.00% |
| R/mod_filters.R   |  100.00% |
| R/mod_plot.R      |  100.00% |
| R/MovieData.R     |   88.41% |
| R/movies_server.R |    0.00% |
| R/movies_ui.R     |    0.00% |

Add branch coverage to see which branches of each `if` and
[`switch()`](https://rdrr.io/r/base/switch.html) the tests take:

``` r

options(covr.branch_coverage = TRUE)
cov <- covr::package_coverage("..")
```

``` r

knitr::kable(covr::tally_coverage(cov, by = "branch"), row.names = FALSE)
```

| filename      | functions  | line | column | branch | label | value |
|:--------------|:-----------|-----:|-------:|-------:|:------|------:|
| R/MovieData.R | filter     |   93 |     11 |      1 | TRUE  |     2 |
| R/MovieData.R | filter     |   93 |     11 |      2 | FALSE |    14 |
| R/MovieData.R | filter     |   96 |     11 |      1 | TRUE  |     1 |
| R/MovieData.R | filter     |   96 |     11 |      2 | FALSE |    15 |
| R/MovieData.R | filter     |   99 |     11 |      1 | TRUE  |     1 |
| R/MovieData.R | filter     |   99 |     11 |      2 | FALSE |    15 |
| R/MovieData.R | filter     |  106 |     11 |      1 | TRUE  |     0 |
| R/MovieData.R | filter     |  106 |     11 |      2 | FALSE |    16 |
| R/MovieData.R | disconnect |  126 |      7 |      1 | TRUE  |    17 |
| R/MovieData.R | disconnect |  126 |      7 |      2 | FALSE |    18 |

[`vignette("code-complexity")`](https://mjfrigaard.github.io/movexplR6/articles/code-complexity.md)
covers the size and complexity of the code.
