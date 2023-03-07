* Change the CAM_CONFIG_OPTS based on your case. Please refer the table below for the example options supported in Earthworks

| Case  | Option  |
|---|---|
| FHS94  | `./xmlchange CAM_CONFIG_OPTS="-phys held_suarez -analytic_ic -nlev 32" ` |
| FKESSLER  | `./xmlchange CAM_CONFIG_OPTS="-nadv_tt 6 -chem none -phys kessler -nlev 26 -dyn mpas --analytic_ic" ` |
| QPC6  | `./xmlchange  CAM_CONFIG_OPTS="-dyn mpas -analytic_ic" ` |
| F2000climo  | `./xmlchange CAM_CONFIG_OPTS=-dyn mpas `  |
| FullyCoupled  | `./xmlchange CAM_CONFIG_OPTS="-dyn mpas" `  |

## Additional Configuration Changes
Use the following commands to set the configurations for your runs (These commands includes the configuration change to CAM_CONFIG_OPTS). These changes are specific to Cheyenne and the paths need to be updated accordingly for other machines. The CIME infrastructure downloads the necessary files at runtime at lower resolutions. But the user needs to manually specify the path in the user namelist at a higher resolution. 
### FHS94
```
    ./xmlchange CAM_CONFIG_OPTS="-phys held_suarez -analytic_ic -nlev 32"
    ./xmlchange DOUT_S=false
    ./xmlchange STOP_OPTION=$STOP_OPT
    ./xmlchange STOP_N=$STOP_N

cat << __EOF_NL_CAM >> user_nl_cam
mpas_block_decomp_file_prefix = '$ATM_BLCK_PRE'
mpas_len_disp = $LEN_DISP
mpas_dt = $ATM_DT
__EOF_NL_CAM
```
### FKESSLER
```
    ./xmlchange CAM_CONFIG_OPTS="-phys kessler -analytic_ic -nlev 32"
    ./xmlchange DOUT_S=false
    ./xmlchange STOP_OPTION=$STOP_OPT
    ./xmlchange STOP_N=$STOP_N

cat << __EOF_NL_CAM >> user_nl_cam
mpas_block_decomp_file_prefix = '$ATM_BLCK_PRE'
mpas_len_disp = $LEN_DISP
mpas_dt = $ATM_DT
__EOF_NL_CAM
```
### F2000climo
```
    ./xmlchange DOUT_S=false
    ./xmlchange STOP_OPTION=$STOP_OPT
    ./xmlchange STOP_N=$STOP_N
    # ./xmlchange LND_DOMAIN_FILE=${LND_DOMAIN}

cat << __EOF_NL_CAM >> user_nl_cam
${ATM_SRF:+drydep_srf_file = '$ATM_SRF'}
${ATM_BND:+bnd_topo = '$ATM_BND'}
${ATM_NCDATA:+ncdata = '$ATM_NCDATA'}
mpas_block_decomp_file_prefix = '$ATM_BLCK_PRE'
mpas_len_disp = $LEN_DISP
&camexp
 mpas_dt = $ATM_DT
 scale_dry_air_mass = -1.0
 cldfrc_sh1 = 0.04
 dust_emis_fact = 0.70D0
 zmconv_ke = 5.0E-6
/
__EOF_NL_CAM

cat << __EOF_NL_CLM >> user_nl_clm
&camexp
  fsurdat = '$LND_FSUR'
/
__EOF_NL_CLM
```
### QPC6-Aquaplanet
```
    ./xmlchange CAM_CONFIG_OPTS="-analytic_ic -nlev 32"
    ./xmlchange DOUT_S=false
    ./xmlchange STOP_OPTION=$STOP_OPT
    ./xmlchange STOP_N=$STOP_N

cat << __EOF_NL_CAM >> user_nl_cam
${ATM_SRF:+drydep_srf_file = '$ATM_SRF'}
mpas_block_decomp_file_prefix = '$ATM_BLCK_PRE'
mpas_len_disp = $LEN_DISP
&camexp
 analytic_ic_type= 'us_standard_atmosphere'
 ${ATM_NCDATA:+ncdata = '$ATM_NCDATA'}
 mpas_dt = $ATM_DT
/
__EOF_NL_CAM
```
### Fully Coupled
```
    ./xmlchange CAM_CONFIG_OPTS="-dyn mpas"
    ./xmlchange DOUT_S=false
    ./xmlchange DEBUG=false
    ./xmlchange REST_OPTION='ndays'
    ./xmlchange REST_N=1
    ./xmlchange STOP_OPTION=$STOP_OPT
    ./xmlchange STOP_N=$STOP_N
    # Run type options
    ./xmlchange RUN_TYPE=hybrid
    ./xmlchange RUN_REFCASE=$(printf "mpas_aos%03d" $RES)
    ./xmlchange RUN_REFDATE=0002-01-01
    ./xmlchange RUN_STARTDATE=0002-01-01
    # Define mesh files
    ./xmlchange OCN_DOMAIN_MESH="/glade/p/univ/ucsu0085/inputdata/oQU${RES}_ESMFmesh.nc"
    ./xmlchange ICE_DOMAIN_MESH="/glade/p/univ/ucsu0085/inputdata/oQU${RES}_ESMFmesh.nc"
    ./xmlchange MASK_MESH="/glade/p/univ/ucsu0085/inputdata/oQU${RES}_ESMFmesh.nc"
    ./xmlchange ATM_DOMAIN_MESH="${ATM_DMN_MESH}"
    ./xmlchange LND_DOMAIN_MESH="${LND_DMN_MESH}"
    ./xmlchange NCPL_BASE_PERIOD='day'
    ./xmlchange ATM_NCPL=$ATM_NCPL
    # Copy the rst file
    [ ! -d ${OUTPUTROOT}/${CASE}/run ] && mkdir -p ${OUTPUTROOT}/${CASE}/run
    RST_DIR="$(printf '/glade/p/univ/ucsu0085/rst_aos_%03dkm' ${RES})"
    vexec "cp ${RST_DIR}/* ${OUTPUTROOT}/${CASE}/run/" 

cat << __EOF_NL_CAM >> user_nl_cam
ncdata = '$ATM_NCDATA'
${ATM_SRF:+drydep_srf_file = '$ATM_SRF'}
${ATM_BND:+bnd_topo = '$ATM_BND'}
mpas_block_decomp_file_prefix = '$ATM_BLCK_PRE'
mpas_len_disp = $LEN_DISP
mpas_dt = $ATM_DT
fincl1 = 'PRECT','vorticity'
__EOF_NL_CAM
cat << __EOF_NL_OCN >> user_nl_mpaso
&decomposition
 config_block_decomp_file_prefix = '/glade/p/univ/ucsu0085/inputdata/mpas-o.graph.info.QU${RES}.part.'
 config_proc_decomp_file_prefix = 'graph.info.part.'
/
&time_integration
 config_dt = '$OCN_CONFIG_DT'
 config_time_integrator = 'split_explicit'
/
__EOF_NL_OCN

cat << __EOF_NL_SI >> user_nl_mpassi
&decomposition
 config_block_decomp_file_prefix = '/glade/p/univ/ucsu0085/inputdata/mpas-o.graph.info.QU${RES}.part.'
 config_proc_decomp_file_prefix = 'graph.info.part.'
/
&seaice_model
 config_dt = $SI_CONFIG_DT
/
__EOF_NL_SI

cat << __EOF_NL_CLM >> user_nl_clm
fsurdat = '$LND_FSUR'
__EOF_NL_CLM
```