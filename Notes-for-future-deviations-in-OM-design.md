So, I think the user could structure a dataframe that contained the parameter changes they wanted. This data frame could look something like:

| param | type_change | year_start | val_or_mean | SD |
| ------- | -------------- | ----------- | ------------- | --- |
| "M_1"  | "fixed"          | 2021          | 0.3               | NA |
| "M_1"  | "fixed"          | 2025          | 0.1               | NA |
| "sel_p_2" | "random" | 2021          |  0.4              | 0.1  |


Maybe need an additional "scope" col for "random"?

I'm not sure if this df should also have inputs for rec devs and implementation error?

