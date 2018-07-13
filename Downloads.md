## Monte Carlo Command Line Application

#### Current Version 4.3:
[MC_v4.3.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.3/MC_v4.3.0Beta.zip)

### Release Notes

* Corrected a bug found in the VTS library: TallyCount was getting incremented inside the fx loop so resulted in (number of Fx) x (actual TallyCount) in the detector output file.  Moved the increment outside the fx loop.  No unit tests can be added to test for this due to the nature of SimulationOutput and not exposing TallyCount.
* Added TallyCount to all detectors in SimulationOutput and added unit tests to verify TallyCount determined correctly.  Found and fixed an error for TallyCount increment in TOfFx and Flu(X,Y,Z,w).
* Updated dependencies in the Vts library

For a list of capabilities and details about the implementation go to the Conventional Monte Carlo page on our [Education](http://www.bli.uci.edu/vp/wiki/index.php/Education) site.

To get a list of parameters and usage, type "mc help" at the command line.

**Requirements:**
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=49981)
* On Linux and Mac: Mono 4.2 - download [here](http://www.mono-project.com/download/)

Useful Tools:
JSON Editor online - for editing the JSON input files, visit [www.jsoneditoronline.org](http://www.jsoneditoronline.org)

## VTS MATLAB Package 

#### Current Version 4.3:
[VTS_MATLAB_v4.3.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.3/VTS_MATLAB_v4.3.0Beta.zip)

### Release Notes

* Changed the colormap to jet for the MATLAB figures
* Corrected a bug found in the VTS library: TallyCount was getting incremented inside the fx loop so resulted in (number of Fx) x (actual TallyCount) in the detector output file.  Moved the increment outside the fx loop.  No unit tests can be added to test for this due to the nature of SimulationOutput and not exposing TallyCount.
* Added TallyCount to all detectors in SimulationOutput and added unit tests to verify TallyCount determined correctly.  Found and fixed an error for TallyCount increment in TOfFx and Flu(X,Y,Z,w).
* Updated dependencies in the Vts library

This release contains sample scripts for the following:
* using MATLAB to call the solvers in the VTS Libraries.
* using MATLAB to call the Monte Carlo tools in the VTS Libraries.

These files will only work for MATLAB on Windows.

**Requirements:** 
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=4998) 
* MATLAB (R2011b and higher)

## Virtual Tissue Simulator (VTS) WPF Application

#### Current Version: Version 2.2
[Vts.Gui.Wpf.Installer.msi](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/releases/download/Version_2.2/Vts.Gui.Wpf.Installer.msi)

### Release Notes
* Updated the OxyPlot colors to remove the ones that were too similar.
* Fixed a crash bug with the DoubleToStringConverter.
* Fixed the height of the information textbox to allow it to fix on the screen at larger resolutions.
* On the Inverse Panel: modified Levenberg-Marquardt method used for inversions to be constrained instead of unconstrained.  This modification was done because the distributed point source inverse solver obtained negative optical properties during the inversion process.
* Fixed some padding and spacing issues with the buttons.

The functionality of this Desktop application mirrors that of our [Silverlight](http://www.virtualphotonics.org/software-silverlight-gui) application.

**Requirements:** 
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=4998)