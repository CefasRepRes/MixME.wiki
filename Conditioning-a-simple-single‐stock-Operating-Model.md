In this first tutorial, we set up a simple single-stock and single-fleet operating model using some sample data provided with the MixME package.
You should be familiar with FLR data objects and methods before starting this tutorial, particularly the 

We will cover the basic structure required for inputs to a MixME simulation and introduce some of the conditioning functions to help build the operating
model. We will then assemble the remaining objects required to run a MixME simulation. For simplicity, we will implement fixed catch advice over the duration of the simulation, so that stock estimation is not required (in reality we will generate perfect observations of the stock that are ignored by the harvest control rule module... more on that later).

Let's load the necessary libraries and load a sample dataset to run our first simulation.

```{r}
## load libraries
library(FLCore)
library(FLFishery)
library(mse)
library(stockassessment)
library(MixME)

## load example data
data("singlestock_MixME_om")
```



This dataset is already conditioned and ready to run, but we're going to first look at some of the inputs.