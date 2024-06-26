First follow the steps outlined in [Obtaining source code](https://github.com/EarthWorksOrg/EarthWorks/wiki/Obtaining-code) to obtain the Earthworks source code and the steps in [EarthWorks Input Data](https://github.com/EarthWorksOrg/EarthWorks/wiki/EarthWorks-Input-Data) to obtain input data files. You should have also read the general [Setup, Build, and Run Instructions](https://github.com/EarthWorksOrg/EarthWorks/wiki/Setup%2C-Build%2C-and-Run-Instructions).

Running EarthWorks cases on GPUs is nearly the same as running a CPU-only cases. However, there are a couple of steps to pay attention to.

## Creating a GPU-enabled case

Start writing a `create_newcase` command and add the flags `--ngpus-per-node <NGPUS> --gpu-type <GPUTYPE> --gpu-offload <OFFLOADTYPE>`. Valid values should be listed in your machine's entry in [ccs_config/machines](https://github.com/EarthWorksOrg/ccs_config_cesm/tree/ew-main/machines).

E.g. to run FHS94 on Derecho with CAM-MPAS on the GPU:

```bash
cime/scripts/create_newcase --run-unsupported --driver nuopc --project <PROJECT_KEY> --input-dir /glade/campaign/univ/ucsu0085/inputdata \
--compiler intel --compset FHS94 --res mpasa120_mpasa120 --case /glade/derecho/scratch/$USER/test.FHS94.mpasa120.gpu --pecount 64 \
--ngpus-per-node 4 --gpu-type a100 --gpu-offload openacc
```

Steps proceed from here as they would normally for a FHS94 case: `cd` to the case directory, make the edits to the XML variables and user\_nl\_\* files, run `./case.setup`, run `./case.build`, and run `./case.submit`.

### Creating a GPU-enabled case with GPU physics

Read all these instructions, especially the **Important NOTE** at the end.

Many compsets in EarthWorks use a simplified set of physics (e.g. FHS94, FKESSLER). When built with GPU flags, only the MPAS-A dycore will run on GPUs in these compsets. There are also GPU-ized physics packages that are only available with non-simplified physics (e.g. F2000climo, QPC6, etc.).

Our most tested compset on GPUs is F2000climo. With GPU flags, only MPAS-A and PUMAS run on GPUs by default. To run the GPU-ized version of RRTMGP, you must edit the `CAM_CONFIG_OPTS` before building a case. From inside a case run something like: `./xmlchange --append CAM_CONFIG_OPTS=" -rad rrtmgp_gpu -pcols 2048"`, then proceed with `./case.build` and other steps.

#### Important NOTE

The number of physics columns (pcols) requested has a drastic effect on the GPU performance (throughput), but may also prevent builds from finishing. When running multiple physics schemes on the GPU (like PUMAS and RRTMGP together), the number of pcols per rank should be increased to improve throughput.

However, on Derecho with NVHPC compilers, 2048 is the maximum value for pcols. Numbers higher than 2048 cause the build to fail in the final link step when creating `cesm.exe`.