This is the second tutorial in a series on conditioning and running simple MixME models. In the [first](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-single%E2%80%90stock-Operating-Model) tutorial, we set up a simple single-stock operating model and assembled all the structures needed to run a MixME simulation. 

In this tutorial, we run this simulation and explore the results of this simulation. Specifically, we will first evaluate the quality of the simulation (checking if there are any errors in the simulation). Then, we will explore fleet and stock dynamics and see if our management objectives have been met.

As previously, we first load the necessary libraries, but we now load pre-assembled inputs to MixME.

```{r}
## load libraries
library(FLCore)
library(FLFishery)
library(mse)
library(stockassessment)
library(MixME)

## load example data
data("singlestock_MixME_input")
```