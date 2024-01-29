This is the third tutorial in a series on conditioning and running simple MixME models. In the [first](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-single%E2%80%90stock-Operating-Model) tutorial, we set up a simple single-stock operating model and assembled all the structures needed to run a MixME simulation. In the [second](https://github.com/CefasRepRes/MixME/wiki/Conditioning-a-simple-mixed-fishery-Operating-Model) tutorial, we set up a simple mixed fishery operating model and ran a simulation with a fixed catch management procedure.

In this tutorial, we re-run this simulation and explore the results of this simulation. Specifically, we will first evaluate the quality of the simulation (checking if there are any errors in the simulation). Then, we will explore fleet and stock dynamics and see if our management objectives have been met. Finally, we will alter the catch target and explore how this impacts the dynamics.

As previously, we first load the necessary libraries, but we now load pre-assembled inputs to MixME.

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

```{r}
res <- runMixME(om  = mixedfishery_MixME_input$om, 
                oem = mixedfishery_MixME_input$oem,
                ctrl_obj = mixedfishery_MixME_input$ctrl_obj,
                args     = mixedfishery_MixME_input$args)
```

