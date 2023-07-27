In this first tutorial, we set up a simple single stock and single fleet operating model using some data kindly provided by the folks behind `FLasher`.

We will cover the basic structure required for inputs to a MixME simulation and introduce some of the conditioning functions to help build the operating
model. We will then assemble the remaining objects required to run a MixME simulation. For simplicity, we will implement fixed catch advice over the duration of the simulation, so that stock estimation is not required (in reality we will generate perfect observations of the stock that are ignored by the harvest control rule module... more on that later).

To start with, recall that 