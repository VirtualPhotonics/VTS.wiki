## Monte Carlo Command Line Application

#### Current Version 3.0:
[MC_v3.0.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_3.0/MC_v3.0.0Beta.zip)

### Release Notes

* Modified all unit tests so that they delete any files or folders that are created during the test.
* Updated all the dependencies in the Vts library

For a list of capabilities and details about the implementation go to the Conventional Monte Carlo page on our [Education](http://www.bli.uci.edu/vp/wiki/index.php/Education) site.

To get a list of parameters and usage, type "mc help" at the command line.

Requirements:
On Windows: .NET Framework 4.0 - download [here](http://www.microsoft.com/downloads/en/details.aspx?familyid=9cfb2d51-5ff4-4491-b0e5-b386f32c0992&displaylang=en)
On Linux and Mac: Mono 4.2 - download [here](http://www.mono-project.com/download/)

Useful Tools:
JSON Editor online - for editing the JSON input files, visit [www.jsoneditoronline.org](http://www.jsoneditoronline.org)

## VTS MATLAB Package 

#### Current Version 3.0:
[VTS_MATLAB_v3.0.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_3.0/VTS_MATLAB_v3.0.0Beta.zip)

### Release Notes

*  In vts_mc_demo.m the pMC results were not correct when the number of tissue layers was greater than 1.  This is because the property PerturbedRegions should be PerturbedRegionsIndices.
* Added an example for R(fx) result to vts_mc_demo.m
* Updated all the dependencies in the Vts library

This release contains sample scripts for the following:
* using MATLAB to call the solvers in the VTS Libraries.
* using MATLAB to call the Monte Carlo tools in the VTS Libraries.

These files will only work for MATLAB on Windows.

Requirements:
On Windows: .NET Framework 4.0 - download [here](http://www.microsoft.com/downloads/en/details.aspx?familyid=9cfb2d51-5ff4-4491-b0e5-b386f32c0992&displaylang=en)
MATLAB (R2011b and higher)