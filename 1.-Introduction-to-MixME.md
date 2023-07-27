#  Introduction to MixME 

MixME is an R package that allows users to simulate the performance of management strategies, also known as management procedures, against the reality of mixed fisheries technical interactions. Following the Management Strategy Evaluation (MSE) paradigm, the 'true' state of the system, where multiple fleets catch multiple stocks resulting in mixed fisheries interactions, is kept strictly separate from the observed system.

MixME is geared towards flexibility, allowing you to tailor all aspects of the management strategy, from specifying how stocks are observed with error,
to provide custom functions for stock estimation and advice generation. However, you may also use the provided built-in routines to rapidly assemble an
off-the-shelf management strategy.

MixME takes a standard input structure irrespective of whether we are setting up a single stock and fleet simulation or the most complex multi-stock and
fleet mixed fisheries simulation. The objects required for MixMe are:

 - _om_: the Operating Model containing data and parameters governing stock and
         fleet dynamics. This includes 
 - _oem_: the Observation Error Model 
 - _ctrl_obj_: the methods and arguments required to carry out each stage of
                 the management procedure
 - _args_: the arguments required to carry out the simulation

The operating model object (*om*) has the following structure:

- *om*: a list containing stock and fleet data and parameters
  - *FLBiols*
    - *FLBiol*: data and parameters for a single stock
      - *n*: stock numbers at age
      - *wt*: individual mean weight at age
      - *m*: natural mortality at age
      - *mat*: proportion mature at age
      - 
  - *FLFisheries*
    - *effort*
    - FLCatches
      - FLCatch: catch data for a single stock
        - ...
        - ...