###### Disclaimer: This Wiki page is meant to be a simple introduction to using `trim`. For more technical information, please see the function documentation within R by using `?trim` or `help(trim)`.

"Trimming" is a process by which we "round" values of a numeric variable to have a specified minimum and/or maximum value. Trimming can be useful in a variety of circumstances, such as "capping" a numeric variable a specific value to reduce the effect of high-valued outliers on predictive algorithms.

Of course, make sure you understand *why* you are trimming before you start brandishing your digital shears at the data.

To illustrate what a trimmed variable might look like, say we have the variable `x=c(1, 2, 3, 4, 5)`. Assume, for our mutual amusement, that we want to create three variables from `x`:

1.  `x` trimmed on the low end at 2 and on the high end at 4
2.  `x` trimmed only on the low end at 2
3.  `x` trimmed only on the high end at 4

The table below shows what the resulting variables would look like, where the values that have changed from `x` are in **bold**.

|  x  | 1. Both sides | 2. Only low | 3. Only high |
|:---:|:-------------:|:-----------:|:------------:|
|  1  |     **2**     |    **2**    |       1      |
|  2  |       2       |      2      |       2      |
|  3  |       3       |      3      |       3      |
|  4  |       4       |      4      |       4      |
|  5  |     **4**     |      5      |     **4**    |

All three of these trimmed versions of `x` can be achieved using the `trim` function:

``` r
library(transform)
x <- 1:5
trim(x, type="value", lo=2, hi=4)
```

    ## [1] 2 2 3 4 4

``` r
trim(x, type="value", lo=2)
```

    ## [1] 2 2 3 4 5

``` r
trim(x, type="value", hi=4)
```

    ## [1] 1 2 3 4 4

`trim` can also trim based on percentiles and will automatically ignore `NA` values contained in `x` (but will preserve there positions in the output for convenience).

For more technical information about `trim`, please review the function documentation within R by using `?trim` or `help(trim)`.

Happy trimming!
