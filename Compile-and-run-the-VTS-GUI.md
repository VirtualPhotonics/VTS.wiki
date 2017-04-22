<p>Once you have pulled the source code from GitHub, you are ready to bring up the code, compile and run the GUI.</p>
<ul>
<li>Browse to the directory where you cloned the VTS from GitHub and open the solution file in Visual Studio &lt;vts_root&gt;/src/Vts.sln</li>
</ul>
<p><img title="SolutionExplorer.png" src="/VirtualPhotonics/VTS/wiki/images/Compiling and running the VTS GUI_SolutionExplorer.PNG" alt="SolutionExplorer" /></p>
<ul>
<li>If you installed the NuGet package manager, either bring in the required packages or&nbsp;allow the packages to&nbsp;download automaticallly, go to tools, Library Package Manager, Package Manager Settings.</li>
</ul>
<p><img src="/VirtualPhotonics/VTS/wiki/images/Compiling and running the VTS GUI_NuGetPackageManager.png" alt="NuGet" /></p>
<ul>
<li>Check the "Allow NuGet to download missing packages during build" checkbox.</li>
</ul>
<p>&nbsp;<img src="/VirtualPhotonics/VTS/wiki/images/Compiling and running the VTS GUI_NuGetPackageManagerSettings.png" alt="NuGet" /></p>
<ul>
<li>Rebuild Solution in Visual Studio (Build menu, Rebuild Solution)</li>
<li>In the Solution Explorer there are several Solution Folders, expand gui</li>
</ul>
<p><img title="SolutionExplorerSiteVisit" src="/VirtualPhotonics/VTS/wiki/images/Compiling and running the VTS GUI_SolutionExplorerSiteVisit" alt="SolutionExplorerSiteVisit" /></p>
<ul>
<li>Right-click on the project Vts.SiteVisit and select 'Set as StartUp Project'</li>
</ul>
<p><img title="SolutionExplorerStartupProject" src="/VirtualPhotonics/VTS/wiki/images/Compiling and running the VTS GUI_SolutionExplorerStartupProject.png" alt="SolutionExplorerStartupProject" /></p>
<ul>
<li>Hit F5 (Debug menu, Start Debugging) to bring up the GUI</li>
</ul>
<p><img title="VTSGUI" src="/VirtualPhotonics/VTS/wiki/images/Compiling and running the VTS GUI_VTSGUI.png" alt="VTSGUI" /></p>
<ul>
<li>The GUI requires Silverlight to run so if you do not have it installed you will receive an install Silverlight notice, follow the onscreen instructions to install Silverlight.</li>
</ul>