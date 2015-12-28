------------------------------------------------------------------------

Under construction
------------------

###### Disclaimer:

``` r
Disclaimer

This Wiki page is meant to be an introduction to using trim.  
For more technical information on using trim, please see the 
function documentation within R by using ?trim or help(trim).
```

`trim` returns a trimmed version of the numeric vector `x` based on `type`.

Simple example using `type="value"`:

|  x  | trim(x, "value", lo=2, hi=4) | trim(x, "value", lo=2) | trim(x, "value", hi=4) |
|:---:|:----------------------------:|:----------------------:|:----------------------:|
|  1  |             **2**            |          **2**         |            1           |
|  2  |               2              |            2           |            2           |
|  3  |               3              |            3           |            3           |
|  4  |               4              |            4           |            4           |
|  5  |             **4**            |            5           |          **4**         |

The process is similar for `type="percentile"`, where there is an intermediate step of calculating the percentiles before doing the trim.

NA values are ignored during the trimming process but are preserved in the output. Building off the previous example:

|  x  | trim(x, "value", lo=2, hi=4) | trim(x, "value", lo=2) | trim(x, "value", hi=4) |
|:---:|:----------------------------:|:----------------------:|:----------------------:|
|  NA |              NA              |           NA           |           NA           |
|  1  |             **2**            |          **2**         |            1           |
|  2  |               2              |            2           |            2           |
|  NA |              NA              |           NA           |           NA           |
|  3  |               3              |            3           |            3           |
|  4  |               4              |            4           |            4           |
|  5  |             **4**            |            5           |          **4**         |
|  NA |              NA              |           NA           |           NA           |
