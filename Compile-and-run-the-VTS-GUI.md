<p>Once you have pulled the source code from GitHub, you are ready to bring up the code, compile and run the GUI.</p>
<ul>
<li>Browse to the directory where you cloned the VTS from GitHub and open the solution file in Visual Studio &lt;vts_root&gt;/src/Vts.sln</li>
</ul>
<p><img title="SolutionExplorer.png" src="http://i3.codeplex.com/Download?ProjectName=virtualphotonics&amp;DownloadId=203377" alt="SolutionExplorer.png" /></p>
<ul>
<li>If you installed the NuGet package manager, either bring in the required packages or&nbsp;allow the packages to&nbsp;download automaticallly, go to tools, Library Package Manager, Package Manager Settings.</li>
</ul>
<p><img src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=virtualphotonics&amp;DownloadId=665174" alt="NuGet" /></p>
<ul>
<li>Check the "Allow NuGet to download missing packages during build" checkbox.</li>
</ul>
<p>&nbsp;<img src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=virtualphotonics&amp;DownloadId=665172" alt="NuGet" /></p>
<ul>
<li>Rebuild Solution in Visual Studio (Build menu, Rebuild Solution)</li>
<li>In the Solution Explorer there are several Solution Folders, expand gui</li>
</ul>
<p><img title="SolutionExplorerSiteVisit.png" src="http://i3.codeplex.com/Download?ProjectName=virtualphotonics&amp;DownloadId=203378" alt="SolutionExplorerSiteVisit.png" /></p>
<ul>
<li>Right-click on the project Vts.SiteVisit and select 'Set as StartUp Project'</li>
</ul>
<p><img title="SolutionExplorerStartupProject.png" src="http://i3.codeplex.com/Download?ProjectName=virtualphotonics&amp;DownloadId=203379" alt="SolutionExplorerStartupProject.png" /></p>
<ul>
<li>Hit F5 (Debug menu, Start Debugging) to bring up the GUI</li>
</ul>
<p><img title="VTSGUI.png" src="http://i3.codeplex.com/Download?ProjectName=virtualphotonics&amp;DownloadId=308394" alt="VTSGUI.png" /></p>
<ul>
<li>The GUI requires Silverlight to run so if you do not have it installed you will receive an install Silverlight notice, follow the onscreen instructions to install Silverlight.</li>
</ul>