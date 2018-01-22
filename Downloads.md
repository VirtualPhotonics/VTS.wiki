## Monte Carlo Command Line Application

#### Current Version 2.5.0:
[MC_v2.5.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_2.5/MC_v2.5.0Beta.zip)

### Release Notes

* Added validation check that R(fx) detectors are not defined when the infile also defines a non-layered tissue (for example, SingleEllipsoidTissue or SingleVoxelTissue).  Added unit tests to test validation code.

For a list of capabilities and details about the implementation go to the Conventional Monte Carlo page on our [Education](http://www.bli.uci.edu/vp/wiki/index.php/Education) site.

To get a list of parameters and usage, type "mc help" at the command line.

Requirements:
On Windows: .NET Framework 4.0 - download [here](http://www.microsoft.com/downloads/en/details.aspx?familyid=9cfb2d51-5ff4-4491-b0e5-b386f32c0992&displaylang=en)
On Linux and Mac: Mono 4.2 - download [here](http://www.mono-project.com/download/)

Useful Tools:
JSON Editor online - for editing the JSON input files, visit [www.jsoneditoronline.org](http://www.jsoneditoronline.org)

## VTS MATLAB Package 

#### Current Version 2.5.0:
[VTS_MATLAB_v2.5.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_2.5/VTS_MATLAB_v2.5.0Beta.zip)

### Release Notes

* Added validation check that R(fx) detectors are not defined when the infile also defines a non-layered tissue (for example, SingleEllipsoidTissue or SingleVoxelTissue).  Added unit tests to test validation code. 

This release contains sample scripts for the following:
* using MATLAB to call the solvers in the VTS Libraries.
* using MATLAB to call the Monte Carlo tools in the VTS Libraries.

These files will only work for MATLAB on Windows.

Requirements:
On Windows: .NET Framework 4.0 - download [here](http://www.microsoft.com/downloads/en/details.aspx?familyid=9cfb2d51-5ff4-4491-b0e5-b386f32c0992&displaylang=en)
MATLAB (R2011b and higher)