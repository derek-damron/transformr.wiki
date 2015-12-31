###### Disclaimer: This Wiki page is meant to be a simple, non-technical introduction to the function `rescale`. For technical information about `rescale`, please see the function documentation within R by using `?rescale` or `help(rescale)`.

Rescaling is a process by which we recalibrate the values of a numeric variable to have a specified distribution or minimum and maximum value. Rescaling can be useful in a variety of circumstances, such as forcing a numeric variable to have values between zero and one so that a predictive algorithm using gradient descent might converge more quickly.

Of course, always make sure you understand ***why*** you are rescaling a variable before you start brandishing your digital shears at the data.

To illustrate what a rescaled variable might look like, say we have the variable `x` that is sampled randomly from . Assume, for our mutual amusement, that we want to create three different variables from `x`:

1.  `x` trimmed on the low end at 2 and on the high end at 4
2.  `x` trimmed only on the low end at 2
3.  `x` trimmed only on the high end at 4

The table below shows what the resulting variables would look like, where the values that have changed from `x` are in **bold**.

![](rescale_files/figure-markdown_github/unnamed-chunk-1-1.png)

`rescale` allows you to quickly do these types of transformations, whether you want use raw values (like the example above) or by percentiles (e.g. rescale the 5% of observations with the highest value).

For more technical information about `rescale`, please see the function documentation within R by using `?rescale` or `help(rescale)`.

Happy rescaleming!
