## Monte Carlo Command Line Application

#### Current Version 2.3:
[MC_v2.3.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_2.3/MC_v2.3.0Beta.zip)

### Release Notes
* Updating the Vts to use version 3.1 of the Meta.Numerics library.
* Updating matlab scripts to include plots for perturbation Monte Carlo results of reflectance vs spatial frequency (pMCROfFx).
* Incorporating the Monte Carlo Post-Processor (MCPP) into this download.  The zip file now includes the MCPP executable and sample infiles.
* MCPP: Adding sample Detectors in the input provider code which provides more examples of post-processor detectors in the infile.

For a list of capabilities and details about the implementation go to the Conventional Monte Carlo page on our [Education](http://www.bli.uci.edu/vp/wiki/index.php/Education) site.

To get a list of parameters and usage, type "mc help" at the command line.

Requirements:
On Windows: .NET Framework 4.0 - download [here](http://www.microsoft.com/downloads/en/details.aspx?familyid=9cfb2d51-5ff4-4491-b0e5-b386f32c0992&displaylang=en)
On Linux and Mac: Mono 4.2 - download [here](http://www.mono-project.com/download/)

Useful Tools:
JSON Editor online - for editing the JSON input files, visit [www.jsoneditoronline.org](http://www.jsoneditoronline.org)

The changes in this release include:
* Updating the Vts to use version 3.1 of the Meta.Numerics library.

## VTS MATLAB Package 

#### Current Version 2.3:
[VTS_MATLAB_v2.3.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_2.3/VTS_MATLAB_v2.3.0Beta.zip)

### Release Notes

The changes in this release include:
* Updating the Vts to use version 3.1 of the Meta.Numerics library.
* Added code in vts_solver_demo.m and VtsSolvers.m to plot fluence in cylindrical coordinates for a two layer tissue model (FluenceOfRhoAndZTwoLayer).    The fluence is determined using a SDA solution for two layer tissues.

This release contains sample scripts for the following:
* using MATLAB to call the solvers in the VTS Libraries.
* using MATLAB to call the Monte Carlo tools in the VTS Libraries.

These files will only work for MATLAB on Windows.

Requirements:
On Windows: .NET Framework 4.0 - download [here](http://www.microsoft.com/downloads/en/details.aspx?familyid=9cfb2d51-5ff4-4491-b0e5-b386f32c0992&displaylang=en)
MATLAB (R2011b and higher)