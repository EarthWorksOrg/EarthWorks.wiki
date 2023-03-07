* Change the CAM_CONFIG_OPTS based on your case. Please refer the table below for the example options supported in Earthworks

| Case  | Option  |
|---|---|
| FHS94  | `./xmlchange CAM_CONFIG_OPTS="-phys held_suarez -analytic_ic -nlev 32" ` |
| FKESSLER  | `./xmlchange CAM_CONFIG_OPTS="-nadv_tt 6 -chem none -phys kessler -nlev 26 -dyn mpas --analytic_ic" ` |
| QPC6  | `./xmlchange  CAM_CONFIG_OPTS="-dyn mpas -analytic_ic" ` |
| F2000climo  | `./xmlchange CAM_CONFIG_OPTS=-dyn mpas ./xmlchange LND_DOMAIN_FILE=domain.lnd.mpasa<res>_gx1v7.201215.nc`  |
| FullyCoupled  | `./xmlchange CAM_CONFIG_OPTS="-dyn mpas" `  |