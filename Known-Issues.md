The best first resources for issues are the open ones on our [Issues Page](https://github.com/EarthWorksOrg/EarthWorks/issues).

## Known Issues
- To run FKESSLER the output variables requested needs to be reduced. Refer to [this section of our FKESSLER script on Cheyenne](https://github.com/NCAR/Earthworks_scripts/blob/75c039d054882f05ac85d1838bb28b55836c7d0a/EWv1_CreateBuildRun/FKESSLER_cheyenne_CBR.sh#L59-L67) for suggested edits..
- Initializing from restart fails. Any configuration (tested with QPC6, F2000Climo, Fully-Coupled) that attempts to restart from a previous run will fail in CAM subroutine `dyn_init`. See [Issue #21](https://github.com/EarthWorksOrg/EarthWorks/issues/21).
- Builds with multiple MPAS components that attempt to use GPUs fail. See [Issue #36](https://github.com/EarthWorksOrg/EarthWorks/issues/36)

