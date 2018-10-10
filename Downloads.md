## Monte Carlo Command Line Application

#### Current Version 4.5:
[MC_v4.5.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.5/MC_v4.5.0Beta.zip)

### Release Notes

* Updated the NuGet packages and removed unused packages.
* Basic Monte Carlo solver did not calculate reflectance results across wavelength correctly.  For ROfRho and ROfFx the RatRho/FxMC arrays needed to be cleared inside the loop over OPs because they are created by a cumulative sum in those methods.  Rest of solution domains don't perform a cumulative sum.

For a list of capabilities and details about the implementation go to the Conventional Monte Carlo page on our [Education](http://www.bli.uci.edu/vp/wiki/index.php/Education) site.

To get a list of parameters and usage, type "mc help" at the command line.

**Requirements:**
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=49981)
* On Linux and Mac: Mono 4.2 - download [here](http://www.mono-project.com/download/)

Useful Tools:
JSON Editor online - for editing the JSON input files, visit [www.jsoneditoronline.org](http://www.jsoneditoronline.org)

## VTS MATLAB Package 

#### Current Version 4.5:
[VTS_MATLAB_v4.5.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.5/VTS_MATLAB_v4.5.0Beta.zip)

### Release Notes

* Changed background color of relative error maps to black.
* Updated the NuGet packages and removed unused packages.
* Basic Monte Carlo solver did not calculate reflectance results across wavelength correctly.  For ROfRho and ROfFx the RatRho/FxMC arrays needed to be cleared inside the loop over OPs because they are created by a cumulative sum in those methods.  Rest of solution domains don't perform a cumulative sum.

This release contains sample scripts for the following:
* using MATLAB to call the solvers in the VTS Libraries.
* using MATLAB to call the Monte Carlo tools in the VTS Libraries.

These files will only work for MATLAB on Windows.

**Requirements:** 
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=4998) 
* MATLAB (R2011b and higher)

## Virtual Tissue Simulator (VTS) WPF Application

#### Current Version: Version 2.3
[Vts.Gui.Wpf.Installer.msi](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/releases/download/Version_2.3/Vts.Gui.Wpf.Installer.msi)

### Release Notes
* Added a "Reset Values" button to the Spectral Panel.
* Updated the strings file to add new text strings, removed the hard-coded text in the panels - to allow for localization.
* Added a French version of the strings resource file.
* Modified complex plots toggle buttons Max and Curve.  The Max selection: 1) for Amplitude/Phase, plot max relative to each amplitude/phase plot  so all max values are 1, 2) for real/imag, plot max for real relative to real plots and imag relative to imag plots.  The Curve selection 1) for Amplitude/Phase, plot plots greater than first, divided by the first amplitude/phase plot, 2) for real/imag, plot real plots greater than first divided by first real plot, plot imag plots greater than first divided by first imag plot.
* Added DoubleToStringConverter to the RangeView and OpticalPropertiesView so that it will put the values in the correct international format.
* Fixed the DoubleToStringConverter to allow converting ints and fixed the unit tests to refect this.
* Modified Forward Solver panel so that when DistributedGaussianSourceSDA solver selected, all time-dependent solution domain options are unavailable because this code is not implemented yet.  Added unit tests to verify code and added unit test to verify TwoLayerSDA selection does not show "use spectral panel inputs" checkbox.
* Fixed unit tests to pass when another language is selected.
* Cleaned up the code to access strings directly from the XAML.

The functionality of this Desktop application mirrors that of our [Silverlight](http://www.virtualphotonics.org/software-silverlight-gui) application.

**Requirements:** 
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=4998)