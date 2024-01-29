This is the third tutorial in a series. In the [first](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-Operating-Model) tutorial, we looked at how to condition a simple single-stock MixME operating model and ran a simulation using a fixed catch management procedure. In this tutorial, we condition a simple mixed fishery operating model comprising two stocks that are each exploited by the same two fleets. As we will see, the steps we take are the same as for the single-stock operating model - the only difference is that they are applied to two stock and fleet structures.

One important note at the outset - we will not be dealing with how to partition fishing mortality and catches into separate fleets or how to link exploitation across stocks for a given fleet. There are a few ways these two processing steps can be done, depending on the available data, but this not specific to MixME[<sup>1</sup>](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-mixed-fishery-Operating-Model#Notes).

As before, let's begin by loading the necessary libraries and sample dataset

```{r}
## load libraries
library(FLCore)
library(FLFishery)
library(mse)
library(stockassessment)
library(MixME)

## load example data
data("mixedfishery_MixME_om")
```

# Operating model structure

We have data for cod (*Gadus morhua*) for the years - 2019, and haddock (*Melanogrammus aeglefinus*) for the years 1993 - 2019.

The steps to assembling a mixed fishery operating model that we can pass to MixME are:

- Estimate historic quota-share for the two fleets
- Project stock n years into the future
- Calculate numbers of both stocks in initial year
- Generate an observation error model

## Generate mixed fishery operating model

# Assemble simulation inputs

# Notes

[<sup>1</sup>](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-mixed-fishery-Operating-Model): Although a quick overview of the main methods to partition stock data and link fleet exploitation might make a useful tutorial series!

In the [second](https://github.com/CefasRepRes/MixME/wiki/Exploring-simulation-outputs) tutorial, we ran this operating model with a constant catch management procedure. 