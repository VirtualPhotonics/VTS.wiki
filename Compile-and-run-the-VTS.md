Once you have pulled the source code from GitHub, you are ready to bring up the code, compile and run the software.
* Browse to the directory where you cloned the VTS from GitHub and open the solution file in Visual Studio &lt;clone_root&gt;\Vts\src\Vts.sln

* Go to the Build menu and select Rebuild Solution, this will bring in all the NuGet packages and rebuild all the projects in the solution.

* Once you have built the VTS, you can run all the unit tests to make sure everything is working. The MCCL application is included in the solution so it can be used to test the VTS library. If you would like to bring in the WPF GUI for modifying the code, follow the directions [Including the WPF Application in the Vts Solution](https://github.com/VirtualPhotonics/VTS/wiki/Including-the-WPF-Application-in-the-Vts-Solution). 
