###### Disclaimer: This Wiki page is meant to be a simple, non-technical introduction to the function `rescale`. For technical information about `rescale`, please see the function documentation within R by using `?rescale` or `help(rescale)`.

Rescaling is a process by which we recalibrate the values of a numeric variable to mimic a specified distribution or have a specific minimum and maximum value. Rescaling can be useful in a variety of circumstances, such as forcing a numeric variable to mimic a standard normal distribution so that relative differences can be analyzed in terms of standard deviations from mean.

Of course, always make sure you understand ***why*** you are rescaling a variable before you start brandishing your digital shears at the data.

To illustrate what a rescaled variable might look like, say we have the variable `x` that is approximately normal with a mean of -3 and a standard deviation of 1/2. Assume, for our mutual amusement, that we want to create two different transformations of `x`:

1.  `x` rescaled to a standard normal variable (i.e. normal with mean of 0 and standard deviation of 1)
2.  `x` rescaled to be between 0 and 1

The graph below shows what the densities of resulting variables would look like compared to `x`.

![](rescale_files/figure-markdown_github/unnamed-chunk-1-1.png)

`rescale` allows you to quickly and conveniently do these types of transformations, whether you want to rescale using a normal-style transformation (e.g. convert into a standard normal) or a min/max-style transformation (i.e. manipulate to have a specific minimum and maximum values).

For more technical information about `rescale`, please see the function documentation within R by using `?rescale` or `help(rescale)`.

Happy rescaling!
