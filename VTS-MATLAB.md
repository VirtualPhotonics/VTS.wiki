# VTS MATLAB Interoperability
## Getting Started with the VTS in MATLAB
### Prerequisites:
.NET 10.0 - download [here](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)<br/>
MATLAB (R2024a and above)

### Notes:
* __Accessing the VTS libraries from MATLAB works in Windows, Mac and Linux. Prior to MATLAB version 2023a it only worked in the Windows version of MATLAB (See [MathWorks](https://www.mathworks.com/help/compiler_sdk/dotnet/matlab-builder-ne-prerequisites.html))__

* __If you do not have the latest version of MATLAB and your version is prior to R2022b, download an older release of the [MATLAB package (Version 8.0)](https://github.com/VirtualPhotonics/VTS/releases/tag/Version_8.0) and use .NET Framework 4.8 - download [here](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)<br/>__
__The minimum MATLAB version for version 8.0 is R2019b and it will only work on Windows.__

### Installation:
Download the latest version of the [VTS MATLAB Package](/VirtualPhotonics/VTS/releases) and extract it to a folder. Go into MATLAB and set this folder to the current folder.

On Linux: Make sure the structures folder has execute permissions using the Linux command "chmod 755 vts/structures".

To access the MATLAB documentation, go to the Home tab, click on "Help", then "Documentation"
![MATLAB Documentation](/VirtualPhotonics/VTS/wiki/images/Getting-Started-MATLAB_Documentation.png)

Click "Supplemental Software" on the left hand panel
![MATLAB Documentation](/VirtualPhotonics/VTS/wiki/images/Getting-Started-MATLAB_SupplementalSoftware.PNG)
Click "VTS Toolbox" on the left hand panel
![MATLAB Documentation](/VirtualPhotonics/VTS/wiki/images/Getting-Started-MATLAB_VTSDocumentation.PNG)

Click on "Getting Started with the VTS Toolbox" for information about accessing the VTS library from MATLAB. There are also links for "Functions", that describes the VTS functions that have MATLAB interoperability, and "VTS Examples" that provides demos of VTS Solvers and VTS Monte Carlo calls.
![Getting-Started-MATLAB_VTS-Examples](https://github.com/user-attachments/assets/d3583e3a-559d-4a4c-9d72-a0fa2d93ac92)

Solver Demo

![Getting-Started-MATLAB_VTS-Examples-Solver-Demo](https://github.com/user-attachments/assets/ceb74df1-115e-4812-922f-eda05a56cb03)

Monte Carlo Demo

![Getting-Started-MATLAB_VTS-Examples-Monte-Carlo-Demo](https://github.com/user-attachments/assets/612d4892-d5ed-4a81-a96f-e5c9b3ad29fd)
