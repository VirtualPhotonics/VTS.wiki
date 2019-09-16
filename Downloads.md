## Monte Carlo Command Line Application

#### Current Version 4.8:
[MC_v4.8.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.8/MC_v4.8.0Beta.zip)

### Release Notes

* Updated all the NuGet packages
* Added unit tests for all methods in FileIO
* Added a reflectance cylindrical fiber detector that sits at the surface of the tissue 
* Added an infinite cylinder tissue region with axis along y-axis and infinite in extent along this axis
* Added tissue type with two concentric cylinder tissue regions within a layer
* Added a fluorescence emission source that reads in Cartesian absorbed energy results from a previous run and generates the source according to the distribution within a specified tissue region according to the absorbed energy in that region
* Added dynamic momentum transfer detectors as a function of spatial frequency
* Fixed paramsweepdelta floating point error (Issue #21)
* Updated xml comments so that documentation is correct
* For linux users, updated GetMonoLibs.sh to use cert-sync instead of obsolete mozroots and check which linux distribution (e.g. debian, RedHat) you're on and cert-sync appropriately
* MCPP: 1) added capability to specify input path using command line directive "inpath" (Issue #22), and 2) fixed bug in use of "outpath" in command line so that *all* files output to outpath folder (Issue #24).

For a list of capabilities and details about the implementation go to the Conventional Monte Carlo page on our [Education](https://education.virtualphotonics.org) site.

To get a list of parameters and usage, type "mc help" at the command line.

Requirements:
On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=49981)
On Linux and Mac: Mono 5.14.0 - download [here](http://www.mono-project.com/download/)

Useful Tools:
JSON Editor online - for editing the JSON input files, visit [www.jsoneditoronline.org](http://www.jsoneditoronline.org)

## VTS MATLAB Package 

#### Current Version 4.8:
[VTS_MATLAB_v4.8.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.8/VTS_MATLAB_v4.8.0Beta.zip)

### Release Notes

* Updated all the NuGet packages
* Added code to plot new dynamic momentum transfer detectors as a function of spatial frequency

This release contains sample scripts for the following:
* using MATLAB to call the solvers in the VTS Libraries.
* using MATLAB to call the Monte Carlo tools in the VTS Libraries.

These files will only work for MATLAB on Windows.

Requirements:
On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=49981)
MATLAB (R2011b and higher)

## Virtual Tissue Simulator (VTS) WPF Application

#### Current Version: Version 2.5
[Vts.Gui.Wpf.Installer.msi](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/releases/download/Version_2.5/Vts.Gui.Wpf.Installer.msi)

### Release Notes
* Updated all the NuGet packages.
* Added the VP icon to the application window.

The functionality of this Desktop application mirrors that of our [Silverlight](https://virtualphotonics.org/software-silverlight-gui) application.

**Requirements:** 
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=4998)