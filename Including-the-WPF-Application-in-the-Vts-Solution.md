The [Silverlight GUI](https://github.com/VirtualPhotonics/Vts.Silverlight/wiki) was recently removed from the Vts Solution so there is currently no integrated GUI application. We have a [WPF application](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/wiki) that replaces all the functionality of the Silverlight application but this is a separate repository. Here are the steps to include this GUI in the Vts Solution.

* [Clone](https://github.com/VirtualPhotonics/VTS/wiki/Getting-Started-in-Windows) the Vts Solution.
* [Clone](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/wiki/Getting-Started) the WPF Solution (can be into the same folder or a separate one).
* Open the Vts.Gui.Wpf solution in Visual Studio ( **_\Vts.Gui.Wpf\Vts.Gui.Wpf.sln_** ).
* Rebuild the solution to bring in the NuGet Packages.
* Close the solution and open the Vts Solution:
    * For Visual Studio 2017 open the solution **_\Vts\src\Vts.sln_**
    * For older Visual Studio versions open the solution **_\Vts\src\Vts-VS2010-2015-Compatible.sln_**
* Click on the ''apps'' folder or you can create a ''gui'' folder and select "Add" > "Existing Project..."

![Add WPF Project](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI.png)

* Browse to the Vts.Gui.Wpf folder and add the **Project** file ( **_\Vts.Gui.Wpf\Vts.Gui.Wpf\Vts.Gui.Wpf.csproj_** ).
* In the Vts.Gui.Wpf project, remove the reference to Vts (this it the NuGet reference)

![Remove Reference](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI-Remove-Reference.png)

* Add in a project reference:
    * Click "Add Reference..."

![Add Reference](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI-Reference.png)

*  Select Projects and click the checkbox next to Vts

<!--- ![Project Reference](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI-Project-Reference.png) --->

* Rebuild the solution.
* To set Vts.Gui.Wpf as the startup project, right click and select "Set as StartUp Project".
* Either hit CTRL + F5 or go to "Debug" > "Start Without Debugging"

![WPF GUI](/VirtualPhotonics/VTS/wiki/images/Including-the-WPF-GUI-Application.png)