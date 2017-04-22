<h1>Build, Test and Run the VTS without Visual Studio</h1>
<p>After&nbsp;pulling down the source code from GitHub&nbsp;and installing the prerequisites</a>, you can run the batch files to build the solution, run the unit tests and bring up the VTS GUI.</p>
<p>There&nbsp;are&nbsp;several batch files (.bat) in the root of the Vts folder for this purpose:</p>
<ul>
<li>BuildTestRelease.bat - This file cleans up all the&nbsp;build folders and&nbsp;calls all other batch files</li>
<li>DesktopBuild.bat - Builds the main desktop projects in the solution</li>
<li>DesktopTests.bat - Runs the unit tests for the desktop projects</li>
<li>SilverlightBuild.bat - Builds&nbsp;the main&nbsp;Silverlight projects in the solution</li>
</ul>
<p>There are also 2 batch files within the solution that are used to create the release versions of MCCL application&nbsp;and the MATLAB package.</p>
<ul>
<li>..\VTS\matlab\CreateRelease.bat</li>
<li>..\VTS\src\Vts.MonteCarlo.CommandLineApplication\CreateRelease.bat</li>
</ul>
<p>To build the entire solution in Debug and Release, right click the BuildTestRelease.bat file and select "Run as administrator".<br /> <span style="color: #ff0000;"><strong>Note: This batch file will delete the build folder, the bin directory in the MonteCarlo.CommandLineApplication project and the Vts_library folder in matlab\vts_wrapper.</strong></span></p>
<p>All the applications and dlls are output to the build folder, the desktop unit test results are output to an XML file in the root folder, TestResults.xml, the Silverlight unit tests and the GUI are run from a browser window.</p>
<p>Each of the batch files can be run separately but DesktopTests.bat does require that all configurations of the Desktop projects have been built.</p>
<p>To build only the desktop projects:</p>
<ul>
<li>Run <strong>DesktopBuild.bat</strong> as administrator</li>
<li>Run <strong>DesktopTests.bat</strong></li>
<li>The MCCL command-line&nbsp;application can be accessed here:<br /> ..\VTS\build\apps\mc\Release\mc.exe</li>
</ul>
<p>To build only the Silverlight projects:</p>
<ul>
<li>Run <strong>SilverlightBuild.bat</strong> as administrator</li>
<li>To run the Silverlight unit tests, open this html&nbsp;page in a browser:<br /> <span style="color: #008000;"><em>..\VTS\src\Vts.Test\Bin\Release\TestPage.html</em></span> <span style="color: #0000ff;"></span></li>
<li>To run the GUI open one of the following html pages in a browser:&nbsp;<br /> <span style="color: #008000;"><em>..\VTS\src\Vts.Gui.Silverlight\Bin\ReleaseWhiteList\TestPage.html (Web Version)</em></span><br /> <span style="color: #008000;"><em>..\VTS\src\Vts.Gui.Silverlight\Bin\Release\TestPage.html (Complete Version)</em></span></li>
</ul>
<p>The MonoBuild.sh file is a shell script for Linux that will build the desktop projects (Silverlight does not work on Linux) and create the build folder. This file requires that Mono be installed on Linux.</p>