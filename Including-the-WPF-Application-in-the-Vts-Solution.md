Some of our repositories reference the VTS Library from NuGet and it can be useful to pull these into the VTS solution to reference the library directly. This can help when making changes to the VTS Library that will be used in the application or for testing and validation purposes. Here are the steps to include the WPF GUI in the VTS Solution.

* [Clone](https://github.com/VirtualPhotonics/VTS/wiki/Getting-Started-in-Windows) the Vts Solution.
* [Clone](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/wiki/Getting-Started) the WPF Solution (can be into the same folder or a separate one).
* Open the Vts Solution:
    * In Visual Studio open the solution **_\Vts\src\Vts.sln_**
* Click on the ''apps'' folder or you can create a ''gui'' folder and select "Add" > "Existing Project..."

![Add WPF Project](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI.png)

* Browse to the Vts.Gui.Wpf folder and add the **Project** file ( **_\Vts.Gui.Wpf\Vts.Gui.Wpf\Vts.Gui.Wpf.csproj_** ).
* Click on the ''tests'' folder and select "Add" > "Existing Project..."
* Browse to the Vts.Gui.Wpf.Test folder and add the **Project** file ( **_\Vts.Gui.Wpf\Vts.Gui.Wpf.Test\Vts.Gui.Wpf.Test.csproj_** ).
* In the Vts.Gui.Wpf & Vts.Gui.Wpf.Test projects, remove the reference to Vts (this it the NuGet reference)

![Remove Reference](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI-Remove-Reference.png)

* Add in a project reference:
    * Click "Add Project Reference..."

![Add Reference](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI-Reference.png)

*  Select Projects and click the checkbox next to Vts
* Rebuild the solution.
* To set Vts.Gui.Wpf as the startup project, right click and select "Set as StartUp Project".
* Either hit CTRL + F5 or go to "Debug" > "Start Without Debugging"

![WPF GUI](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI-Application.png)

**NOTE: To bring in other projects and test projects simply follow these directions for the .csproj files of your choice, this can also be done with your own projects. To avoid adding any of these projects to the solution, commit any modified library files but omit the Vts.sln file.**