**NOTE:** As of 2025 July 31, some EarthWorks data is available for Derecho users in the normal CESM data location: "/glade/campaign/cesm/cesmdata/inputdata"

EarthWorks leverages CESM resources as much as possible - this is true with the input data for simulations as well. Most configurations will be able to fetch input data automatically while creating, setting up, building, and running a case. Some cases (especially at higher resolution) use input data that was generated specifically for EarthWorks.

The input data is located at "/glade/campaign/univ/ucsu0085/inputdata" on NCAR's GLADE filesystem. Users on NCAR HPC systems can add `--input-dir /glade/campaign/univ/ucsu0085/inputdata` to their `create_newcase` command to get access to all EarthWorks input data (or other equivalent such as changing `DIN_LOC_ROOT` after creating a case).

If you have a [Globus](https://www.globus.org/) Account please try using our Globus Collection: [EarthWorks Input Data](https://app.globus.org/file-manager?origin_id=a27b4468-d394-4845-8e10-040f126bbc47&origin_path=%2F).

Otherwise, please reach out to the EarthWorks team by raising an [Issue](https://github.com/EarthWorksOrg/EarthWorks/issues) to obtain a copy for your own machine.

