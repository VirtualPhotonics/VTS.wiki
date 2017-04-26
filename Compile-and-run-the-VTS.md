Once you have pulled the source code from GitHub, you are ready to bring up the code, compile and run the GUI.
* Browse to the directory where you cloned the VTS from GitHub and open the solution file in Visual Studio &lt;clone_root&gt;\Vts\src\Vts.sln

![Solution Explorer](/VirtualPhotonics/VTS/wiki/images/Compile-and-run-the-VTS_Solution-Explorer.png)
* If you installed the NuGet package manager, either bring in the required packages or&nbsp;allow the packages to&nbsp;download automaticallly, go to tools, Library Package Manager, Package Manager Settings.

![NuGet Package Manager](/VirtualPhotonics/VTS/wiki/images/Compile-and-run-the-VTS_NuGet-Package-Manager.png)

* Check the __"Allow NuGet to download missing packages"__ checkbox.

![NuGet Package Manager Settings](/VirtualPhotonics/VTS/wiki/images/Compile-and-run-the-VTS_NuGet-Package-Manager-Settings.png)

* Rebuild Solution in Visual Studio (Build menu, Rebuild Solution)

* In the Solution Explorer there are several Solution Folders, expand gui

![Solution Explorer Gui](/VirtualPhotonics/VTS/wiki/images/Compile-and-run-the-VTS_Solution-Explorer-Gui.png)

* Right-click on the project Vts.SiteVisit and select __"Set as StartUp Project"__

![Set as StartUp Project](/VirtualPhotonics/VTS/wiki/images/Compile-and-run-the-VTS_Set-As-StartUp-Project.png)

* Hit F5 (Debug menu, Start Debugging) to bring up the GUI

![Vts Gui](/VirtualPhotonics/VTS/wiki/images/Compile-and-run-the-VTS_Gui.png)
* The GUI requires Silverlight to run so if you do not have it installed you will receive an install Silverlight notice, follow the onscreen instructions to install Silverlight.

* Once you have built the VTS there will be a __build__ folder at the root of the Vts folder. This folder contains the build versions of all the applications and core dll. If you run the batch file __BuildTestRelease.bat__ as Administrator from the root folder, this will build all Solution Configurations as well as creating the package releases for MCCL and MATLAB (zip files). For more information about the batch files see [Build, Test and Run the VTS without Visual Studio](/VirtualPhotonics/VTS/wiki/Without-Visual-Studio).

![Build folder](/VirtualPhotonics/VTS/wiki/images/Compile-and-run-the-VTS_build-folder.png)
