This is the third tutorial in a series on conditioning and running simple MixME models. In the [first](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-single%E2%80%90stock-Operating-Model) tutorial, we set up a simple single-stock operating model and assembled all the structures needed to run a MixME simulation. In the [second](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-mixed-fishery-Operating-Model) tutorial, we set up a simple mixed fishery operating model and ran a simulation with a fixed catch management procedure. This operating model comprising two stocks (cod and haddock) that are each exploited by the same two demersal otter trawl fleets (OTB_A and OTB_B).

In this tutorial, we re-run this simulation and explore the results of this simulation. Specifically, we will first evaluate the quality of the simulation (checking if there are any errors in the simulation). Then, we will explore fleet and stock dynamics, and see if our management objectives have been met. Finally, we will alter the catch target and explore how this impacts the dynamics.

As previously, we first load the necessary libraries, but we now load pre-assembled inputs to MixME. These inputs are identical to the objects we assembled in the previous tutorial; specifically, a mixed fishery operating model, an observation error model for the two stocks, a fixed catch management procedure specifying catches of 1000 tonnes for each stock, and a 20-year simulation.

```{r}
## load libraries
library(FLCore)
library(FLFishery)
library(mse)
library(stockassessment)
library(MixME)

## load example data
data("mixedfishery_MixME_input")
```

# Run the simulation

The loaded inputs are already configured and ready to run, so we can simply plug them into `runMixME`.

```{r}
res <- runMixME(om  = mixedfishery_MixME_input$om, 
                oem = mixedfishery_MixME_input$oem,
                ctrl_obj = mixedfishery_MixME_input$ctrl_obj,
                args     = mixedfishery_MixME_input$args)
```
# Understanding MixME outputs

An overview of the structure of MixME simulation outputs is given [here](https://github.com/CefasRepRes/MixME/wiki/Introduction-to-MixME#mixme-output-structure). To quickly recap, **om** contains the stock and fishery structure that is now updated with the landings, discards and stock numbers and fleet effort in each simulation year. **ctrl_obj** and **args** are the 

Collectively, the outputs from a MixME simulation contains all the necessary information to reconstruct much of the perceived state that drives management advice generation. This means that diagnosing strange simulation dynamics is possible without re-running and disassembling potentially time-consuming and computationally-costly simulations.

## Check simulation quality

The first thing we should check is the quality of the simulation. Were there any years when the management procedure failed to generate advice? Were there any years where the forward projection module failed to optimise fleet effort? Are there any over-quota catches that, in a simulation without implementation error, could suggest that effort optimisation was poor?

This is where the tracking object proves to be very useful. We can see that there were no management procedure failures.[<sup>1</sup>](https://github.com/CefasRepRes/MixME/wiki/Exploring-simulation-outputs#Notes) **iterfail** is a matrix of years by iterations (or replicates) where advice successes and failures are recorded as '0' and '1', respectively. When an advice failure occurs, a '1' is recorded in each subsequent year of that iteration, regardless of whether or not advice failure persists.

```{r}
## Check for advice failure
apply(res$tracking$iterfail, 1, mean)
```

Additionally, there were no effort optimisation failures. **optim** records the optimised objective function value and the convergence status in each years and iteration. Convergence is '0' in all years, denoting successful convergence. If we encountered convergence problems, we might want to check **message** for the convergence message returned by the optimisation algorithm. **message** also contains the 'rescale' metric - which is consistently `NA` here. This is an optional procedure (disabled by default) where effort is re-scaled down if quota over-shoot exceeds some value to bring the overall over-shoot to zero.

```{r}
## Check for effort optimisation failure
res$tracking$optim

## Check effort optimisation message
res$tracking$message
```

Consistent with this, over-quota catches are smaller than 1 kg. **overquota** records the over-quota catch for each stock by each fleet in every year and iteration. On balance, the simulation has performed well!

```{r}
## Check over-quota catches
round(res$tracking$overquota,3)["cod",,,1]
round(res$tracking$overquota,3)["had",,,1]

## What is the maximum overshoot?
max(res$tracking$overquota, na.rm = TRUE)
```

# Explore stock and fleet dynamics

## Stock dynamics

Stock and fleet dynamics can be rapidly evaluated by plotting time-series summaries with `plot_timeseries_MixME`, specifying the specific property of interest. The figures are mostly stock-focused, allowing for the plotting of stock spawning biomass, overall fishing mortality and total catch.

```{r}
plot_timeseries_MixME(res, quantity = "ssb")
plot_timeseries_MixME(res, quantity = "fbar")
plot_timeseries_MixME(res, quantity = "catch")
```



```{r}
```

We can distinguish between 

It is often useful to calculate a 'risk' metric for each stock - a measure of risk that stock safety or long-term viability is compromised by implementing a given management procedure. MixME defines risk as the proportion of iterations (read replicates) in each year where stock spawning biomass falls below the biological limit reference point ($B_{lim}$). We haven't yet defined $B_{lim}$ for our two stocks but we can do this now.

The figure for risk is not exceptionally informative because we only have one replicate, so the only two possible values are '0' or '1'. However, we can see that $B_{lim}$ is not breached at any point in the simulation.

```{r}
## Add reference points
hcrpars <- list(cod = c(Blim = 107000), 
                had = c(Blim = 9227))
res$ctrl_obj$phcr <- mseCtrl(args   = list(hcrpars = hcrpars))

## Plot risk time-series
plot_timeseries_MixME(res, quantity = "risk")
```

## Fleet dynamics

## Mixed fisheries interactions

A quick look at the effect of mixed fisheries technical interactions on the overall uptake of catch advice is possibly by plotting a time-series of the % overall quota uptake for each stock.

```{r}
plot_timeseries_MixME(res, quantity = "uptake")
```

One of the fundamental objectives of mixed fisheries simulations is to characterise the 'choke' stock for each fleet - this is the first quota that is fully consumed by the fleet. 

```{r}
## Check choke stock
res$tracking$choke
```

## System perception 

# Changing management parameters

Constraining cod and haddock catches to 1000 tonnes each allowed both stocks to massively increase over the course of the 

# Notes

[<sup>1</sup>](https://github.com/CefasRepRes/MixME/wiki/Exploring-simulation-outputs#check-simulation-quality): This is not surprising. The manage procedure is returning a fixed catch target for each stock. There is no stock-estimation or short-term forecast to go awry. 