This is a technical description of the MSE procedure used in SSMSE. This is intended for those who would like more insight into how SSMSE works, but do not wish to read the source code. *Please note that this page, like SSMSE, is still in active development*

# Implemented

## Conditioning the OM and sampling from the OM

For each scenario, SSMSE starts with the user providing a fitted Stock Synthesis model (or selecting an model from the SSMSE package) to use as an OM. For each iteration of the scenario, SSMSE turns the SS fitted model into an OM and runs it once with no estimation with Stock Synthesis in order to get the "true" values. If desired, the model can also produce a bootstrapped data set from SS. Otherwise, the expected values in SS and some sampling functions implemented in the R package can be used to get a dataset. 

## First iteration of the MSE

The dataset is then used to run an estimation model or used in a proxy for the estimation model to determine reference points and management quantities, and forecast catch for the next n years.



## Feedback from EM into OM: extending model years on each iteration

The catch for the next n years before the next assessment is then added where it can be used to produce true values and (if desired) sampled data for the next n years. These new data values can be appended to the original dataset and then used to get the next round of reference points and management quantities. 

We choose to do this by extending the OM model years instead of trying to extend the OM in the forecasting period.

To feedback from EM into the OM, SSMSE extends the end year of the model each iteration, adds in dummy data using -fleet (SS ignores for fitting, but will produce expected values/bootstrap if selected in data.ss_new) and real input for catch (either as catch or F depending on which is feasible). Model is run without estimation and then predicted values (to then sample from the "true values" of the OM) or bootstrap values (sampling already has occured) are used.
  - Pros: no limitation on numbers of years that can added, some past examples
  - Cons: Need to be careful that this method is working properly. E.g., dummy values need to be put in for the indices/comp data we want expected values/ bootstrap sample for, but we need to be careful to make sure these dummy values don’t influence the model in any way. Seems to be some small bugs in SS that will need to be fixed (e.g., some bug with comps seems to exists, cannot use this technique for mean size at age data)

## Notes on F in Stock Synthesis

There are 3 options for estimating F in Stock Synthesis: Pope's, estimating F params, and hybrid. In the context of an OM, pope's or hybrid could be used to specify catch in the OM and have SS try to match it. Estimating the F params could be used if we want to specify F values, as setting initial F values in the control file will make SS use those values if we run the model without estimation. Some comments from Rick about using the 3 methods in the context of an OM:

> In this regard [using a Stock Synthesis model as an OM], Pope's is essentially a deprecated method.  If you use Pope's, then SS finds the midseason harvest rate (not F) that will match the input catch, then it later calculates Z=ln(Nsuvivors/Nbegin) and then gets F=Z-M.  The Z is used for inseason interpolation to get expected values for observations. If you use hybrid, then SS does a Pope calculation, turns that harvest rate into an approximation of F, then tunes the F and Z over a few loops to get a better fit to input catch... Hybrid has better safeguards [than Pope's] against catch being too big.

# Future steps

Making the implemented code more general so it can be used in a wider variety of situations will be the next steps. In particular:

- Using OMs and EMs Multiple survey and fishing fleets
- Adding recruitment deviations to the OM
- Allowing a model using any SS F method to work as an OM
- Allow models with parameter deviations to work as OMs (requires running SS from the .par file b/c no way to set parameter deviations in the control file)

