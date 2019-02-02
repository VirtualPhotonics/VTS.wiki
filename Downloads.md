## Monte Carlo Command Line Application

#### Current Version 4.6:
[MC_v4.6.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.6/MC_v4.6.0Beta.zip)

### Release Notes

* Added capability to perform parameter sweep on N using parameter "nphot" (to distinguish from "n" of OPs).  Added unit test for this and also 2D parameter sweep.
*  Found and fixed a bug in the code when running unit tests on Linux using parameter sweeps.
* Updated the code to allow the user to specify sweeps with non-uniformly spaced values.  New directive is paramsweeplist=<Parameter>,NumVals,Val1,Val2,...  Added unit test to verify output of this new directive is correct.
* Added new detector Flu(rho,z,ft) and unit test.  Beefed up unit test for Flu(x,y,z,ft) to check the integral of fluence sums to Atot/mua as I did in unit test for Flu(rho,z,ft).
* Updated MATLAB post-processing to plot results of newly added Flu(rho,z,omega) detector.
* Added a new detector Flu(fx,z) and unit test.
* Added Flu(fx,z) to SimulationInputProvider and added code to MATLAB post-processing code to verify and plot results.
* Added post-processing for existing detector ROfFxAndTime and verified results.

For a list of capabilities and details about the implementation go to the Conventional Monte Carlo page on our [Education](http://www.bli.uci.edu/vp/wiki/index.php/Education) site.

To get a list of parameters and usage, type "mc help" at the command line.

**Requirements:**
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=49981)
* On Linux and Mac: Mono 5.14.0 - download [here](http://www.mono-project.com/download/)

Useful Tools:
JSON Editor online - for editing the JSON input files, visit [www.jsoneditoronline.org](http://www.jsoneditoronline.org)

## VTS MATLAB Package 

#### Current Version 4.6:
[VTS_MATLAB_v4.6.0Beta.zip](https://github.com/VirtualPhotonics/VTS/releases/download/Version_4.6/VTS_MATLAB_v4.6.0Beta.zip)

### Release Notes

* Fixed a bug in VtsSpectroscopy call to IntralipidScatterer to use vol_frac instead of VolumeFraction.  Added vol_frac to MieScatterer call.  Added two examples using Intralipid and Mie scatterer specifications.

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