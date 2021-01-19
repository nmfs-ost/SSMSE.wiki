I think the user could structure a dataframe that contained the parameter changes they wanted. This data frame could look something like:

| param | type_change | year_start | val_or_mean | SD |
| ------- | -------------- | ----------- | ------------- | --- |
| "M_1"  | "fixed"          | 2021          | 0.3               | NA |
| "M_1"  | "fixed"          | 2025          | 0.1               | NA |
| "sel_p_2" | "random" | 2021          |  0.4              | 0.1  |


Maybe need an additional "scope" col for "random"?

I'm not sure if this df should also have inputs for rec devs and implementation error?


# Pseudocode
For each iteration of the MSE loop:
1. Look if year_start is in the options
2. If so, add into the OM. For ex, if M_1 has a fixed change:
  - Find the M_line within the year range; if it doesn't match, skip and warn
  - Change init. (for devs, would do this with env. vars, maybe?) Map values to the right years
  - would need to extend the data as the model gets extended (or, is it possible to add future years early?)

# Time varying parameters: which approach?

There are blocks, env linages, and devs in SS. Probably just need to use 1 of these in the context of an OM. I am not sure which would be the easiest way to do this.

# Use cases
1. User wants random value for each year into the future
2. User wants a new selectivity pattern each year in the future
3. User wants to add a new fleet to sample length comps from
4. User wants to add in a red tide year

# to do next
- [ ] Implement this just to change M (start with pseudocode if seems necessary)
- [ ] Investigate diff tv approaches and which one should be used. How will the .par file come into play here?
- [ ] Figure out scenarios for adding or removing pieces of the model, such as entire fleets. Can this be incorporated into the approach described here?

- [ ] Do we need to consider allowing structural changes for the EM? or leave to the user?
- [ ] Think about what helper functions could be included to help users set this up?  Maybe 1 to create column names, maybe 1 to get the col names, maybe to create the df for something simple?
