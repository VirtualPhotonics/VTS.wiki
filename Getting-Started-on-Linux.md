## Prerequisites
* An installation of git.  To install on Ubuntu 16.04, bring up a terminal window and type:
```
sudo apt-get update
sudo apt-get install git
git config --global user.name "yournamehere"
git config --global user.email "youremailaddresshere" 
```
* An installation of mono 
```
sudo apt-get install mono-complete
``` 
* An installation of monodevelop (optional).  Unfortunately Ubuntu 16.04 is broken for ASP.NET.  To work around, bring up a terminal window and follow the instructions on the link:  https://brendaningram.com/article/how-to-fix-monodevelop-on-ubuntu-16-04/.  In case the website goes away, commands are:
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb http://download.mono-project.com/repo/debian alpha main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
sudo apt-get update
sudo apt-get install mono-devel mono-complete ca-certificates-mono mono-xsp4
sudo apt-get install monodevelop=5.10.0.871-0xamarin2
sudo apt-get install monodevelop-nunit
```
## Getting the Source Code
Clone the source code from GitHub using the command:
```
git clone https://github.com/VirtualPhotonics/vts.git
```
This will create a directory "vts" in your current directory.
## Building the Code    
* Using Monodevelop:
  * Bring up MonoDevelop and open solution Vts-Mono.sln in vts/src
  * Right click "Vts-Mono" in left column window and select "Rebuild Vts-Mono".
  * To execute any application, click on project (e.g. Vts.MonteCarlo.CommandLineApplication) and select "Options".  Under "Run" "General" input any "Parameters" the application (e.g. infile=infile_one_layer_all_detectors.txt).
  * To execute any unit tests (notated by a ending ".Test"), right click and select "Run Item".
* Using commandline:
```
cd vts
./GetMonoLibs.sh
./MonoBuild.sh
```
To execute any application, e.g. Monte Carlo CommandLine (MCCL):
```
cd src/Vts.MonteCarlo.CommandLineApplication/bin/Debug
```
To generate sample infiles for MCCL
```
mono mc.exe geninfiles
```
To run MCCL with sample infile
``` 
mono mc.exe infile=infile_one_layer_all_detectors.txt
```

