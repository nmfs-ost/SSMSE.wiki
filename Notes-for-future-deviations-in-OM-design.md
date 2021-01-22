# important design questions to figure out:

1. How should users refer to which parameters they want to modify? The names in the control.ss_new file? The par file names? The names in SS_read_par_3.30? Something else?
  - r4ss::SS_read_par_3.30 uses the names from the control file list, which makes the par file easier to read. These may be the names to use, as users could also read in their model using the r4ss functions to see the names that they should use in their data frame. 

2. How to input custom values for a parameter? A list of lists (by iteration) for a column (does the "custom vals" like the one below work)?
  
# Example data frame
I think the user could structure a dataframe that contained the parameter changes they wanted. This data frame could look something like:

| param | type_change | year_start | val_or_mean | SD |        scope | scenario | custom_vals |
| ------- | -------------- | ----------- | ------------- | --- | --- | ---------| ------|
| "M_1"  | "fixed"          | 2021          | 0.3 | NA | NA | "scen_1" | NA |
| "M_1"  | "fixed"          | 2025          | 0.1 | NA | NA |  "scen_2" | NA |
| "sel_p_2" | "random" | 2021          |  0.4   | 0.1  | 1 (or name)?| "scen_2" | NA |
| "sel_p_1  | "manual"  | 2021          | NA      | NA  | NA | "scen_2| list(list(0.1:0.3), list(0.3:0.1)) | 

I'm not sure if this df should also have inputs for rec devs and implementation error? Probably yes? Note the "manual" one just shows vals for 2 iterations.

Need the scenario names for each line? Or is it better to have 1 data frame per scenario as a list? Probably a broader question to think about for the other user inputs?

# Pseudocode
For each iteration of the MSE loop:
1. Look if year_start is in the options
2. If so, add into the OM. For ex, if M_1 has a fixed change:
  - Find the M_line within the year range; if it doesn't match, skip and warn
  - Change init. (for devs, would do this with env. vars, maybe?) Map values to the right years
  - would need to extend the data as the model gets extended (or, is it possible to add future years early?)

# Time varying parameters: which approach?

There are blocks, env linages, and devs in SS. NV thinks that **deviations** may be the way to go, as in all cases we will need to modify the par file. This is probably the most direct way to do it (no neeed to add new blocks, add data to the data file; just modify the ctl file line and the par file at the appropriate location)

We will have to consider what to do if there are already time varying parameters in the original OM. Maybe stop them at the original model end year, then add then add on deviations as needed?

# Use cases
1. User wants random value for each year into the future
2. User wants a new selectivity pattern each year in the future
3. User wants to add a new fleet to sample length comps from
4. User wants to add in a red tide year
5. User wants to use a t distribution to sample randome values for a catchability parameter for each year into the future (use a custom or manual input option)

# to do next
- [ ] Brainstorm this collaboratively to come up with the design
- [ ] Implement this just to change M (start with pseudocode if seems necessary)
- [ ] Investigate diff tv approaches and which one should be used. How will the .par file come into play here?
- [ ] Figure out scenarios for adding or removing pieces of the model, such as entire fleets. Can this be incorporated into the approach described here?

- [x] Do we need to consider allowing structural changes for the EM? or leave to the user? Leave to user!
- [ ] Think about what helper functions could be included to help users set this up?  Maybe 1 to create column names, maybe 1 to get the col names, maybe to create the df for something simple?
- [ ] What documentation needs to be written to help the user?
