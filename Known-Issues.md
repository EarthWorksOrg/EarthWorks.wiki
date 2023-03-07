## Known Issues
- To run FKESSLER the output variables requested needs to be reduced. Refer to [this section of our FKESSLER script on Cheyenne](https://github.com/NCAR/Earthworks_scripts/blob/75c039d054882f05ac85d1838bb28b55836c7d0a/EWv1_CreateBuildRun/FKESSLER_cheyenne_CBR.sh#L59-L67) for help.
- 30 km runs of Fully Coupled compset with GNU fails at run-time when writing monthly diagnostic output.
- One file of MPAS-SI must be built without optimization or model runs including it will fail in the first timestep due to "failing State validation checks." See EarthWorksOrg/cime [PR#1](https://github.com/EarthWorksOrg/cime/pull/1) and [PR#2](https://github.com/EarthWorksOrg/cime/pull/2) for more context.
- Fully oupled code fails to build on the Gust system with both intel and gnu compiler. This issue is specific to the Gust system and we are tracking down the software and system configuration differences between Gust and Cheyenne systems.
- Building with the cray-libsci libraries and Intel compilers on Cray Systems (Gust) causes a run-time error. This configuration throws a segmentation fault due to the incompatibility of libsci and Intel. Just use the Intel mkl library instead.
