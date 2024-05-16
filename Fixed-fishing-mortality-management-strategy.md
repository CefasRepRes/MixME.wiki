In previous tutorials, we conditioned a mixed fishery operating model comprising two stocks (cod and haddock) exploited by two fleets (A and B) and simulated the performance of a fixed catch management strategy. It did not go well! Simulations showed that there was a large underutilisation of haddock quota that was exacerbated as the two stocks recovered to high biomass. Perhaps the problem is that the fixed catch management strategy is too rigid and our catch target should vary as biomass increases (or decreases).

In this tutorial, we assemble and performance-test a fixed fishing mortality management strategy. Fishing mortality is not a directly observable property and is usually estimated by fitting a population model to available data. MixME can certainly accommodate model-based management procedures, and we will explore how such a management procedure can be specified in a future tutorial. For now, we will not be estimating fishing mortality in this way - we will assume that we can perfectly observe the stock without error.

Let's begin by loading the necessary libraries and sample dataset.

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

# Generate the Operating Model and Observation Error Model

We've already carried out the conditioning steps needed to construct a simple mixed fishery operating model and single-stock observation error model in previous tutorials, so we can simply repeat this process here.

```{r}
out <- calculateQuotashare(stks = mixedfishery_MixME_om$stks, flts = mixedfishery_MixME_om$flts, verbose = TRUE)
mixedfishery_MixME_om$stks <- out$stks
mixedfishery_MixME_om$flts <- out$flts

out <- stfMixME(mixedfishery_MixME_om,
                method = "yearMeans", 
                nyears = 20, 
                wts.nyears = 3, 
                sel.nyears = 3, 
                qs.nyears = 3, 
                verbose = TRUE)
## Overwrite outputs
mixedfishery_MixME_om$stks <- out$stks
mixedfishery_MixME_om$flts <- out$flts

## initial projection year
iy = 2020

## arbitrary effort-based target for each fleet
ctrlArgs <- lapply(1:length(mixedfishery_MixME_om$flts), function(x) {
  list(year = iy,
       quant = "effort",
       fishery = names(mixedfishery_MixME_om$flts)[x],
       value = 1)
})
ctrlArgs$FCB <- makeFCB(biols = mixedfishery_MixME_om$stks, 
                        flts = mixedfishery_MixME_om$flts)

## Generate effort-based FLasher::fwd forecast control
flasher_ctrl <- do.call(FLasher::fwdControl, ctrlArgs)

omfwd <- FLasher::fwd(object    = mixedfishery_MixME_om$stks, 
                      fishery   = mixedfishery_MixME_om$flts, 
                      control   = flasher_ctrl)

mixedfishery_MixME_om$stks$had@n[,ac(iy)] <- omfwd$biols$had@n[,ac(iy)]
mixedfishery_MixME_om$stks$cod@n[,ac(iy)] <- omfwd$biols$cod@n[,ac(iy)]

## convert FLBiol to FLStocks
stk_oem <- FLStocks(lapply(mixedfishery_MixME_om$stks, function(x) {
  
  ## identify where corresponding catch occurs in fleet structure
  catch <- sapply(mixedfishery_MixME_om$flts, function(y) which(names(y) %in% name(x)))
  
  ## coerce to FLStock
  xx <- as.FLStock(x, mixedfishery_MixME_om$flts, full = FALSE, catch = catch)
  
  ## remove excess data
  stock.n(xx)[] <- NA
  stock(xx)[]   <- NA
  harvest(xx)[] <- NA
  
  ## return result
  return(xx)
}))
```

# Assemble simulation inputs

The `makeMixME` helper function already allows for a template fixed fishing mortality management procedure. However, there are several arguments that need to be updated. Since the lag in management implementation is 0, so the current year is also the management implementation year, we need don't need to carry out a forecast to estimate future stock status. However, we **DO** need to carry out a forecast to translate our fishing mortality target into a corresponding catch target. This is handled internally by MixME (although we can also supply a custom function to carry out this forecast if we wanted to).

Firstly, we need to ensure that the dimensions of the observed stock give me stock information to the current year (catch timing is 0). Next, we update the age ranges used to calculate mean fishing mortality in the management procedure.

```{r}
input <- makeMixME(om = mixedfishery_MixME_om, 
                   catch_obs = stk_oem, 
                   management_lag = 0, 
                   management_type = "fixedF", 
                   parallel = FALSE)

## observation error model
input$oem@args$catch_timing$cod <- 0
input$oem@args$catch_timing$had <- 0

input$oem@observations$stk$cod@range[c("minfbar","maxfbar")] <- c(2,4)
input$oem@observations$stk$had@range[c("minfbar","maxfbar")] <- c(3,5)

## check estimation module
input$ctrl_obj$est@args$estmethod$cod
input$ctrl_obj$est@args$estmethod$had

## update HCR
input$ctrl_obj$hcr@args$hcrmethod$cod
input$ctrl_obj$hcr@args$hcrmethod$had

input$ctrl_obj$hcr@args$ftrg$cod <- 0.28  # use MSY f-target
input$ctrl_obj$hcr@args$ftrg$had <- 0.353 # use MSY f-target

## Check initial projection year
input$args$iy

## Update fbar ranges
input$args$frange$cod <- c("minfbar" = 2, "maxfbar" = 4)
input$args$frange$had <- c("minfbar" = 3, "maxfbar" = 5)
```

# Run MixME simulation

```{r}
res <- runMixME(om  = input$om, 
                oem = input$oem,
                ctrl_obj = input$ctrl_obj,
                args     = input$args)
```

# Understanding MixME outputs

## Check simulation quality

Management advice generation is good and effort optimisation is successful throughout the simulation.

```{r}
## Check for advice failure
apply(res$tracking$iterfail, 1, mean)

## Check for effort optimisation failure
res$tracking$optim

## Check for effort optimisation message
res$tracking$message

## Check quota uptake
res$tracking$uptake["cod",,,1]
res$tracking$uptake["had",,,1]

## Check maximum overshoot
max(res$tracking$overquota, na.rm = TRUE)
```

## Explore stock and fleet dynamics

Our fixed fishing mortality targets allow both stocks to rebuild, although haddock spawning stock biomass quickly stabilised. The realised fishing mortality for cod is exactly the target mortality, but haddock fishing mortality is considerably lower than target. This translates to an overall increase in cod catches but slightly lower long-term haddock catches than at the start of the simulation. 

As can be inferred from these catch patterns, cod is the choke stock for both stocks and 100 % cod quota uptake is achieved. Nevertheless, the degree of haddock quota underutilisation is much lower than the picture we saw for the fixed catch management procedure. Here, circa 61 % of the overall haddock quota is taken.

```{r}
## plot stock properties
plot_timeseries_MixME(res, quantity = "ssb")
plot_timeseries_MixME(res, quantity = "fbar", minyr = 2020)
plot_timeseries_MixME(res, quantity = "catch")
plot_timeseries_MixME(res, quantity = "uptake")

## Check choke stock
res$tracking$choke
```

Fishing fleet effort is constant throughout the simulation - a consequence of the linear relationship between effort and fishing mortality. Risk is effectively 0 for both stocks.

```{r}
## plot fleet properties
plot_timeseries_MixME(res, quantity = "effort", minyr = 2020, maxyr = 2038)

## Add reference points
hcrpars <- list(cod = c(Blim = 107000),# 
                had = c(Blim = 9227))  # https://doi.org/10.17895/ices.advice.5897
res$ctrl_obj$phcr <- mseCtrl(args   = list(hcrpars = hcrpars))

## Plot risk time-series
plot_timeseries_MixME(res, quantity = "risk")
```

## Conversion of fishing mortality target to catch target

We can explore how the management procedure translates the inputted fishing mortality target into the realised catch target that is implemented in the forward projection module. We can see that the fishing mortality target is constant over time, whilst catch target from each stock varies from year to year. Interestingly, the cod catch target consistently increases over the course of the simulation, whereas haddock catch target initially increases before decreasing and stabilising. Lastly, the tracking object tells us that the realised fishing mortality for cod is consistent with the target - as we would expect, given that both fleets are choked by cod.

```{r}
## Target fishing mortality
res$tracking$cod$stk["hcr.adv",]
res$tracking$had$stk["hcr.adv",]

## Stock TAC
res$tracking$cod$advice[1,,]
res$tracking$had$advice[1,,]

## Fleet quota
res$tracking$quota["cod",,,]
res$tracking$quota["had",,,]

## Implemented fishing mortality
res$tracking$cod$stk["F.om",]
res$tracking$had$stk["F.om",]
```

