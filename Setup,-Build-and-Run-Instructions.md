* Follow steps in [Obtaining source code](https://github.com/EarthWorksOrg/EarthWorks/wiki/Obtaining-code) to obtain the Earthworks source code. You can find the components inside `cd ./my_earthworks_sandbox/components`
* Create a new case using. 

```
cime/scripts/create_newcase --compset <compset_name> --res <resolution_name> --case <Path_to_scratch_space> --run-unsupported --machine <machine_name> --compiler <compiler_name> --pecount <num_cores> --project <project_key>
```

* Set appropriate value for `--project <project_key>`, `--pecount <num_cores>`, and `--driver nuopc`
* Here are possible values for other options while creating a case. Please refer the table below.

| Option  | FHS94  | FKESSLER  | F2000Climo  | QPC6  | Fully Coupled  |
|---|---|---|---|---|---|
| --compset <compset_name>  | FHS94  | FKESSLER  | F2000climo  | QPC6  | FullyCoupled  |
| --res <resolution_name>  | mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030  |  mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030 |  mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030 | mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030  |  mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030 |
| --machine <machine_name> | cheyenne, gust  | cheyenne, gust   |  cheyenne, gust  | cheyenne, gust   | cheyenne, gust   |
| --compiler <compiler_name> | intel, gnu  | intel, gnu   | intel, gnu   | intel, gnu   |  intel, gnu  | 

* Here is an example command to create a new case for FHS94 at 60km resolution on Cheyenne with Intel compiler
```
cime/scripts/create_newcase --compset FHS94 --res mpasa060_mpasa060 --case /glade/scratch/$USER/test.FHS94.mpasa060.che.intel --run-unsupported --machine cheyenne --compiler intel --pecount 36 --project UCSU0085
```
* Successful run of the above command will create the case in the specified location. 

* Go to the directory where your case was created 
```
cd /glade/scratch/$USER/test.FHS94.mpasa060.che.intel
```
* You can change the configuration options using the `xmlchange` utility provided by the CIME infrastructure
* Change the CAM_CONFIG_OPTS based on your case. Please refer the table below for the example options supported in Earthworks

| Case  | Option  |
|---|---|
| FHS94  | `./xmlchange CAM_CONFIG_OPTS="-phys held_suarez -analytic_ic -nlev 32" ` |
| FKESSLER  | `./xmlchange CAM_CONFIG_OPTS="-nadv_tt 6 -chem none -phys kessler -nlev 26 -dyn mpas --analytic_ic" ` |
| QPC6  | `./xmlchange  CAM_CONFIG_OPTS="-dyn mpas -analytic_ic" ` |
| F2000climo  | `./xmlchange CAM_CONFIG_OPTS=-dyn mpas ./xmlchange LND_DOMAIN_FILE=domain.lnd.mpasa<res>_gx1v7.201215.nc`  |
| FullyCoupled  | `./xmlchange CAM_CONFIG_OPTS="-dyn mpas" `  |

* After successfully changing the desired CAM_CONFIG_OPTS, a few other config options needs to be changed based on the case. Please refer to our scripts [here](https://github.com/NCAR/Earthworks_scripts) for the complete list.
* Run `./case.setup` to setup the case
* Run `./case.build` to build the case
* And finally `./case.submit` to run the case

 



