* Change the CAM_CONFIG_OPTS based on your case. Please refer the table below for the example options supported in Earthworks

| Case  | Option  |
|---|---|
| FHS94  | `./xmlchange CAM_CONFIG_OPTS="-phys held_suarez -analytic_ic -nlev 32" ` |
| FKESSLER  | `./xmlchange CAM_CONFIG_OPTS="-nadv_tt 6 -chem none -phys kessler -nlev 26 -dyn mpas --analytic_ic" ` |
| QPC6  | `./xmlchange  CAM_CONFIG_OPTS="-dyn mpas -analytic_ic" ` |
| F2000climo  | `./xmlchange CAM_CONFIG_OPTS=-dyn mpas `  |
| FullyCoupled  | `./xmlchange CAM_CONFIG_OPTS="-dyn mpas" `  |

## Additional Configuration Changes
### FHS94
```

```
### FKESSLER
```

```
### F2000climo
```

```
### QPC6-Aquaplanet
```

```
### Fully Coupled
```

```