###### Disclaimer: This Wiki page is meant to be a simple, non-technical introduction to the function `corral`. For technical information about `corral`, please see the function documentation within R by using `?corral` or `help(corral)`.

Corralling is a process by which we group together uncommon or uninteresting values of a categorical variable. Corralling can be useful in a variety of circumstances, such as grouping together infrequent values of a categorical variable to produce cleaner tables and plots.

Of course, always make sure you understand ***why*** you are corralling a variable before you start brandishing your digital shears at the data.

To illustrate what a corralled variable might look like, say we have the variable `x` that consists of five different colors. Assume, for our mutual amusement, that we want to create two different transformations of `x`:

1.  `x` corralled to keep the two most common colors and group all less common colors
2.  `x` corralled to keep Red and Green and group all other colors

The table below shows what the resulting variables would look like, where the values that have changed from `x` are **bolded**.

|    x   | 1. Two most common colors | 2. Red and Green |
|:------:|:-------------------------:|:----------------:|
|   Red  |            Red            |        Red       |
|   Red  |            Red            |        Red       |
|   Red  |            Red            |        Red       |
|  Blue  |            Blue           |     **Other**    |
|  Blue  |            Blue           |     **Other**    |
|  Green |         **Other**         |       Green      |
| Orange |         **Other**         |     **Other**    |
|  Pink  |         **Other**         |     **Other**    |

`corral` allows you to quickly and conveniently do these types of transformations, whether you want to corral based on the most common groups or groups you are explicitly interested in.

For more technical information about `corral`, please see the function documentation within R by using `?corral` or `help(corral)`.

Happy corralling!
