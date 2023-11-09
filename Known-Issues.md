## Known Issues
- To run FKESSLER the output variables requested needs to be reduced. Refer to [this section of our FKESSLER script on Cheyenne](https://github.com/NCAR/Earthworks_scripts/blob/75c039d054882f05ac85d1838bb28b55836c7d0a/EWv1_CreateBuildRun/FKESSLER_cheyenne_CBR.sh#L59-L67) for help.
- NVHPC compilers won’t build any of the V2 release compsets by default. Line 65 of hcoio_read_std_mod.F90 breaks Fortran free format line length convention.
  - Once the offending line is split into multiple, builds succeed. This has been fixed upstream and will be fixed for EarthWorks in a future release. See [CAM Issue #871](https://github.com/ESCOMP/CAM/issues/871) for more information.
- Initializing from restart fails. Any configuration (tested with QPC6, F2000Climo, Fully-Coupled) that attempts to restart from a previous run will fail in CAM subroutine dyn_init. 
- FullyCoupled compset Intel OneAPI compilation fails with internal compiler error. Build output states:
```
error #5633: **Internal compiler error: segmentation violation signal raised** Please report this error along with the circumstances in which it occurred in a Software Problem Report. Note: File and line given may not be the explicit cause of this error. compilation aborted for mpas_seaice_core_interface.F
```