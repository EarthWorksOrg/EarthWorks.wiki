First, follow steps in [Obtaining source code](https://github.com/EarthWorksOrg/EarthWorks/wiki/Obtaining-code) to obtain the Earthworks source code and [EarthWorks Input Data](https://github.com/EarthWorksOrg/EarthWorks/wiki/EarthWorks-Input-Data) to obtain input data files. Additional documentation about using CIME: [CIME Users Guide](https://esmci.github.io/cime/versions/master/html/users_guide/index.html)

A new case can be created with a command like:

```
cime/scripts/create_newcase --run-unsupported --driver nuopc  --project <project_key> --input-dir </path/to/EWInputdata> --compiler <compiler_name> --res <resolution_name> --compset <compset_name>  --case </path/to/CASENAME>
```

* Set appropriate value for `--project <project_key>` according to the machine and your allocations
* The `--input-dir` should point to where you have download EarthWorks inputdata. See: [EarthWorks Inputdata](https://github.com/EarthWorksOrg/EarthWorks/wiki/EarthWorks-Inputdata)
* `--pecount <num_cores>` may be added to set the number of processor elements (ranks/tasks) to run the case with

Please refer to the table below for possible values for other options while creating a case. See [Known Issues](https://github.com/EarthWorksOrg/EarthWorks/wiki/Known-Issues) for noted incompatibilities:

| Option                     | FHS94                                                                      | FKESSLER                                                                   | F2000Climo                                                                 | QPC6                                                                       | Fully Coupled                                                    |
| -------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| --compset <compset_name>   | FHS94                                                                      | FKESSLER                                                                   | F2000climo                                                                 | QPC6                                                                       | 2000_CAM60_CLM50%SP_MPASSI_MPASO_SROF_SGLC_SWAV                  |
| --res <resolution_name>    | mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030, mpasa015_mpasa015 | mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030, mpasa015_mpasa015 | mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030, mpasa015_mpasa015 | mpasa120_mpasa120, mpasa060_mpasa060, mpasa030_mpasa030, mpasa015_mpasa015 | mpasa120_oQU120, mpasa060_oQU060, mpasa030_oQU030, mpasa015_o015 |
| --compiler <compiler_name> | nvhpc, intel-oneapi, intel-classic, gnu                                    | nvhpc, intel-oneapi, intel-classic, gnu                                    | nvhpc, intel-oneapi, intel-classic, gnu                                    | nvhpc, intel-oneapi, intel-classic, gnu                                    | nvhpc, intel-oneapi, intel-classic, gnu                          |

**NOTE:** FullyCoupled requires the compset's long_name when creating a case/test.

# Example case creation
Here is an example command to create a new case (named `test.FHS94.mpasa060.che.intel`) for FHS94 at 60km resolution on Cheyenne with Intel compiler.

1. From within your EarthWorks clone on Cheyenne run this command:
```
cime/scripts/create_newcase --run-unsupported --driver nuopc --project <PROJECT_KEY> --input-dir /glade/campaign/univ/ucsu0085/inputdata --compiler intel --compset FHS94 --res mpasa060_mpasa060 --case /glade/scratch/$USER/test.FHS94.mpasa060.che.intel --pecount 36
```
- GPU Flags
```
cime/scripts/create_newcase --run-unsupported --driver nuopc --project <PROJECT_KEY> --input-dir /glade/campaign/univ/ucsu0085/inputdata --compiler intel --compset FHS94 --res mpasa060_mpasa060 --case /glade/scratch/$USER/test.FHS94.mpasa060.che.intel --pecount 36 --ngpus-per-node 4 --gpu-type a100 --gpu-offload openacc
```

2. Successful run of the above command will create the case in the specified location (`/glade/scratch/$USER`). 
3. Go to the directory where your case was created: `cd /glade/scratch/$USER/test.FHS94.mpasa060.che.intel`
4. You can change the configuration options using the `xmlchange` utility provided by the CIME infrastructure and by editing the `user_nl_${component}` files.
	- Please refer to our scripts [here](https://github.com/NCAR/Earthworks_scripts) for the complete of configurations to change before setting up a specific case.
5. Run `./case.setup` to setup the case
6. Run `./case.build` to build the case
7. And finally `./case.submit` to run the case
