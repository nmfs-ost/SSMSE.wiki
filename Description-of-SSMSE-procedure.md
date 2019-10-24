This is a technical description of the MSE procedure used in SSMSE. This is intended for those who would like more insight into how SSMSE works, but do not wish to read the source code. *Please note that this page, like SSMSE is still in active development*

# Implemented
For each scenario, SSMSE starts with the user providing a fitted Stock Synthesis model (or selecting an model from the SSMSE package) to use as an OM. For each iteration of the scenario, SSMSE turns the SS fitted model into an OM and runs it once with no estimation with Stock Synthesis in order to get the "true" values. If desired, the model can also produce a bootstrapped data set from SS. Otherwise, the expected values in SS and some sampling functions implemented in the R package can be used to get a dataset (not yet implemented). The dataset is then used to run an estimation model (not yet implemented) or used in a proxy for the estimation model to determine reference points and managment quantities.

# Future steps: feedback from the first iteration of EM into OM (and for each iteration thereafter)

## General plan

The catch for the next n years before the next assessment is then added (possibly with implemenation error) back into the SS operating model, where it can be used to produce true values and (if desired) sampled data for the next n years. These new data values can be appended to the original dataset and then used to get the next round of reference points and management quantities. 

## Exploring how to do feedback from EM into OM: extending model years vs. using forecast period

There are at least two potential options for exploring feedback from EM into the OM. Note that in both cases, some changes in SS will be necessary to get working as expected:

1. Extend the end year of the model each iteration, add in dummy data using -fleet (SS ignores for fitting, but will produce expected values/bootstrap if selected in data.ss_new) and real input for catch (either as catch or F depending on which is feasible). Model is run without estimation and then use predicted values (to then sample from the "true values" of the OM) or bootstrap values (sampling already has occured).
  - Pros: no limitation on numbers of years that can added, some past examples
  - Cons: Need to be careful that this method is working properly. E.g., dummy values need to be put in for the indices/comp data we want expected values/ bootstrap sample for, but we need to be careful to make sure these dummy values don’t influence the model in any way. Seems to be some small bugs in SS that will need to be fixed (e.g., some bug with comps seems to exists, cannot use this technique for mean size at age data)

2. Use forecasting period within SS. The end yr of the model will remain the same, but extra yrs will be added to forecast for each feedback loop iteration of the EM back into the OM. Dummy data in forecast period will be added in (no need to worry about contributing to model fit). Model is run without estimation and then use predicted values (to then sample from the "true values" of the OM) or bootstrap values (sampling already has occured).
  - Pros: Nathan understands forecast module well, probably less likely to have “dummy” data influence the model 
  - Cons: SS currently has 20 (maybe 50 soon?) year forecasting limit, which would not be sufficient; extending the amount can slow down SS for all users. Cannot use this technique for mean size at age data, so would need to make some changes in SS.


