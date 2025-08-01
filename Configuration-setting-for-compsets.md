## Change CAM\_CONFIG\_OPTS
You may have to run `./xmlchange --append CAM_CONFIG_OPTS=###` in a few scenarios.
* To select a 32 or 58 level you should use the appropriate `-nlev=###`. 32 is the default for many compsets. You will need to set this for 58 levels
* FHS94, FKESSLER, and QPC6 use analytic initial conditions with the MPAS-A dycore. You may have to add this option yourself.

E.g. to request 58 levels and ensure analytic initial conditions are used, after running `./case.setup`, use: `./xmlchange --append CAM_CONFIG_OPTS=" -nlev=58 -analytic_ic"`.

## Additional Configuration Changes

None in-particular seem to stand out to mention.

You may want to see [this comment in EarthWorksOrg/MPAS-SeaIce PR#26](https://github.com/EarthWorksOrg/mpas-seaice/pull/26#issuecomment-3140756338) for some direction on using spun-up initial condition files.