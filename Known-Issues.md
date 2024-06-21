The best first resources for issues are the open ones on our [Issues Page](https://github.com/EarthWorksOrg/EarthWorks/issues).

## Known Issues
- Initializing from restart fails. Any configuration (tested with QPC6, F2000Climo, Fully-Coupled) that attempts to restart from a previous run will fail in CAM subroutine `dyn_init`. See [Issue #21](https://github.com/EarthWorksOrg/EarthWorks/issues/21).
- New cam_dev files cause non-simple physics compsets to fail. This has implications for any compset that uses cam_dev/CAM7 physics, including the `ew-rel` category of tests. See [Issue #55](https://github.com/EarthWorksOrg/EarthWorks/issues/55).
- Performance and Value of PCOLS for Earthworks GPU physics. Without modifying the value for PCOLS, GPU-ized physics schemes have poor performance. However, setting the value too high causes builds to fail during the final link step. See [Issue #56](https://github.com/EarthWorksOrg/EarthWorks/issues/56).
