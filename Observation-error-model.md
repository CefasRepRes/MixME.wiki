The Observation Error Model (OEM) defines the methods for the observation of the system. This includes observations of commercial catches catches and scientific surveys, but more fundamentally also defines the overall structure of the system as required by the Management Procedure (MP). If management resolves fleets, then the OEM returns stock biological information (in the form of `FLBiols`) and fleet catch information (in the form of `FLFisheries`) separately. If fleets are not resolved (as is the case for 99% of MPs), then the biological and catch information are combined in to a single structure (`FLStocks`).

# Inputs

We've already introduced the general structure of the OEM input object [here](https://github.com/CefasRepRes/MixME/wiki/Introduction-to-MixME), but we now want to break down what each of these inputs and arguments mean. The input OEM object is an FLR object that defined by the `mse` package, but has a neat layout that satisfies the requirements for MixME - so we use it here!

## Observation structure

The *observations* slot of the OEM contains elements for stocks (*stk*) and indices (*idx*).

Scientific survey indices may be age-structured or a lump of biomass.

## Observation error

In a typical Management Strategy Evaluation, catch and survey observations will be with observation error. However, you might want to carry out more exploratory simulations that do not have this layer of complexity.

In MixME, observation error is pre-sampled

# Methods

The OEM is applied iteratively over each stock. This imposes the constraint that observations of one stock cannot depend on the observations of another stock. This assumption is probably fine for the vast, vast majority of mixed fisheries MSE.

At this point, we need to consider the argument *use_stk_oem*. If `TRUE`, then a user-supplied OEM observation object is populated with observed historical landings and discards (and hence overall catches). If `FALSE`, then the observation structure is directly derived from the Operating Model (OM).

The value of supplying an OEM observation structure is that biological parameters (individual stock, landings and discards mean weights-at-age, proportion mature-at-age, and instantaneous natural mortality-at-age), which are not dynamically observed within the simulation, can differ from the true parameter values.

Important note: supplying an OEM observation structure is currently the only way of specifying an `FLStock` observation structure.

# Outputs