***

Few people benefit from open source code that is difficult to use.  To this end, here are three user-centric ideas that inform the development of **transform**:

#### 1. Users should be able to easily read a function call and understand what will occur.

###### Call it *readability*.

The functions within **transform** are designed to be as readable as possible.  

For example, `trim(x, lo=-1, hi=1)` can be read as "Trim **x** at **-1** and **1**".

#### 2. Users should be able to transition between different functions with a minimal investment in learning or remembering syntax.

###### Call it *consistency*.

The functions within **transform** all follow the same general layout of `f(x, type, ...)` where:

  * `f` is the function being called
  * `x` is the vector being acted upon
  * `type` is the keyword that determines what steps are taken to create the output
  * `...` are additional arguments for the function `f` that cannot be generalized (e.g. `lo` in `trim` or `groups` in `corral`)

#### 3. Users should be able to use functions by specifying as few arguments as possible.

###### Call it *convenience*.

The functions within **transform** are designed to have "smart" defaults that (hopefully) minimize the amount of programming necessary in common use cases.

For example, the default `type` argument for `trim` is `"smart"`, which will trim based on percentiles if `lo` and `hi` are between zero and one and trim based on values otherwise.  It is the user's prerogative to manually specify the `type` for each individual use of `trim`, but why not try to make like a little bit easier where possible? :)
