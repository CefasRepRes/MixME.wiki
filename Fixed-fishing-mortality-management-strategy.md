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
  xx <- as.FLStock(x, mixedfishery_MixME_om$flts, catch = catch)
  
  ## remove excess data
  stock.n(xx)[] <- NA
  stock(xx)[]   <- NA
  harvest(xx)[] <- NA
  
  ## return result
  return(xx)
}))
```

# Assemble simulation inputs

The `makeMixME` helper function already allows for a template fixed fishing mortality management procedure. However, there are several arguments that need to be updated. Since the lag in management implementation is 0, ...

```{r}
input <- makeMixME(om = mixedfishery_MixME_om, 
                   catch_obs = stk_oem, 
                   management_lag = 0, 
                   management_type = "fixedF", 
                   parallel = FALSE)

## observation error model
input$oem@args$catch_timing$cod <- 0
input$oem@args$catch_timing$had <- 0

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