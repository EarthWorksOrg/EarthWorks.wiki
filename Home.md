EarthWorks

# Earthworks Documentation
Earthworks is a collaborative project between Colorado State University (CSU), National Center for Atmospheric Research (NCAR), and Others. Earthworks is based on [cesm2_3_beta08](https://github.com/ESCOMP/CESM/tree/cesm2_3_beta08). 

# Repository Structure
Earthworks is hosted in a separate space [EarthworksOrg](https://github.com/EarthWorksOrg). Current release of Earthworks is based on [cesm2_3_beta08](https://github.com/ESCOMP/CESM/tree/cesm2_3_beta08) tag. 

# Earthworks supported configurations
The following compsets are supported in Earthworks
EarthWorks supports a set of CESM compsets of increasing complexity and realism. However, in EarthWorks the atmosphere, ocean and sea ice are all based on the  MPAS dynamical core framework. The supported testcases  range from atmospheres with idealized physics,to full CAM6-MPAS atmospheres coupled to additional components to form  Earth System Models. The test cases include:

* **FHS94**. The HELD-SUAREZ test case replaces the CAM physics package with a simple relaxation of the temperature field toward a zonally symmetric equilibrium profile and simple linear drag at the lower boundary. This test case follows the specifications outlined by Held and Suarez (1994), Bull. Amer. Met. Soc., 75, 1825-1830. Because of its long run time (1200 days) this idealized case is supported in EarthWorks only at the 120 km resolution with 32 layers. The FHS94 test case and compset are described in more detail at: [held-suarez](https://www2.cesm.ucar.edu/models/simpler-models/held-suarez.html)

* **FKESSLER**: Is a moist baroclinic wave test case with KESSLER microphysics. The version tested here uses the CAM-MPAS model. Like FHS94, KESSLER is a simplified model for validating the dynamical core and is supported in EarthWorks only at the 120 km resolution with 32 layers. The 10-day test, and the validation its results, is  described in: [fkessler](https://www2.cesm.ucar.edu/models/simpler-models/fkessler/index.html)

* **F2000Climo**: Present day (2000) atmosphere + (CTSM) land surface with prescribed (data) ocean. See [f2000climo](https://www2.cesm.ucar.edu/models/cesm2/config/compsets.html) for configuration details.

* **QPC6 (AquaPlanet)**: is an idealized global atmospheric model in which the planetary surface is covered by water. Most commonly, the sea surface temperature is prescribed by an analytic zonal  distribution in latitude.  For an analysis of CESM (CAM5) results for the AquaPlanet test case, see for example Brian Medeiros,  David L. Williamson,  Jerry G. Olson, Reference Aquaplanet climate in the Community Atmosphere Model, Version 5. JAMES, Volume 8, Issue 1, March 2016. [QPC6](http://dx.doi.org/10.1002/2015MS000593). See [QPC6-AquaPlanet](https://www2.cesm.ucar.edu/models/cesm2/config/compsets.html) for compset details.

* **Fully Coupled**:  CAM-MPAS Atmosphere 32 layers / MPAS Ocean / MPAS Sea ice on identical icosahedral grids; plus CTSM land,  and stub runoff, glacier, and wave components. Initial condition is a Jan 1 atmosphere, and ocean and sea ice restarts from one year into a spin up from rest and Levitus climatology.

* [Setup, Build, and Run Instructions](https://github.com/EarthWorksOrg/EarthWorks/wiki/Setup,-Build-and-Run-Instructions)

# Known Issues
1. 
