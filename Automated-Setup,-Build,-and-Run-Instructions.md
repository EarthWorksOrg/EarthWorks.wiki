# [Earthworks scripts](https://github.com/NCAR/Earthworks_scripts/tree/main)
For simplicity, we have written a few scripts to automate the setup, build, and run of all five supported compsets in Earthworks on both Cheyenne and gust. You can find the scripts in the following location
* Earthworks on Cheyenne [EW_Cheyenne](https://github.com/NCAR/Earthworks_scripts/tree/main/EWv1_CreateBuildRun)
* Earthworks on Gust [EW_Gust](https://github.com/NCAR/Earthworks_scripts/tree/main/gust_scripts)

Here are instructions to use the scripts to setup, build, and run earthworks compsets.
```
git clone git@github.com:NCAR/Earthworks_scripts.git
```
* Cheyenne specific scripts are present in `Earthworks_scripts/EWv1_CreateBuildRun`
* Gust specific scripts are present in `Earthworks_scripts/gust_scripts`

## Script Usage
* Select the appropriate script based on the machine and compset name.

```
./<script_name> --srcroot <path_to_earthworks_src_dir> --casedir <path_to_create_case>
```
* Use `./<script_name> --help` to see other options the scripts support.

## Changing resolution and compiler in the script
* Edit the script to change the resolution. Supported options `RESS=("120" "60" "30")`. Multiple compiler options in the same script is supported.
* Edit the script to change the compiler. Support options `C_SUITES=("intel" "gnu")`. Multiple compiler options in the same script is supported.
* Additionally, `NTASKSS=""` can be modified case with more number of cores other than default.

