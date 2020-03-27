SSMSE attempts to use functions that are as independent as possible (so that it is possible to write unit tests for any function), but are called within the wrapper functions in script runSSMSE.R (including run_SSMSE, run_SSMSE_scen, and run_SSMSE_iter).

SSMSE attempts to balance having too many R scripts (e.g., one per function) with in the R subdirectory with having so few that the scripts are long and functions are impossible to find. Refactoring which scripts functions are found in may need to be reevaluated as the package grows.  Here are descriptions of each of the scripts (as of 3/27/2020).

| R script name  | Description   |
| -------------  | ------------- |
| checkinput.R     | Check inputs to various functions in the package. |
| extendOM.R       | Extend the OM beyond the initialization. |
| initOM.R         | Initialize the OM. |
| manipulate_EM.R  | Change the EM. |
| parse_MS.R       | Get new catch from EM or proxy based on the management strategy. |
| runSS.R          | Run stock synthesis models. |
| runSSMSE.R       | Run the high-level wrapper functions. |
| utils.R          | Utility functions (e.g., move files, get generic values) |




Note also that testthat scripts mirror the names of the scripts in the R subdirectory (e.g., functions in R script initOM.R are tested in the script test-init.OM.R.