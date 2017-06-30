# Monte Carlo Post-Processor (MCPP)

The Monte Carlo Post-Processor (MCPP) comes bundled with the Monte Carlo Command Line Application (MCCL) download (see Downloads tab above).  The MCPP is used to post-process a baseline MCCL simulation and generate results quickly without running another simulation.  Pertinent information (e.g. path lengths and number of collisions in each tissue region) for each photon from the baseline simulation is stored in a database then retrieved by the MCPP to provide detector results. The MCPP is useful:
1. when you would like to change detector bin sizes and regenerate the results,
2. to generate results for various mua values in the tissue using Beer's law, and
3. to run perturbation Monte Carlo.
More information about these items is described below.  The MCCL download includes MCPP sample input files, infile_PostProcessor_xxx.txt. 

## General MCPP Description

There is a sample MCCL infile "infile_two_layer_ROfRho_with_db.txt" that includes an example of how to generate the baseline database.  In the "Options" section of the infile, under "Databases", a "DiffuseReflectance" database is shown.  The "DiffuseReflectance" option is specified if diffuse reflectance type detectors are needed (for diffuse transmittance detectors "DiffuseTransmittance" would be used, for specular reflectance "SpecularReflectance" would be used). After running MCCL with this infile (e.g. type "mc infile=infile_two_layer_ROfRho_with_db.txt") a folder is created named "two_layer_ROfRho_with_db" and within this folder a database "DiffuseReflectanceDatabase" and information file "DiffuseReflectanceDatabase.txt" are created.  

To post-process the information in the database:
1. Run the option "geninfiles" using the MCPP, e.g. type "mc_post geninfiles".  This will generate sample MCPP infiles.
2. Copy the sample infile "infile_PostProcessor_ROfRho.txt" to a name of your choice, e.g. "infile_PostProcessor_ROfRho_with_db.txt".  This will save your edits in case you happen to run geninfiles again and overwrite the file.  Edit the new infile and specify the "InputFolder" to be "two_layer_ROfRho_with_db" and "DatabaseSimulationInputFilename" to be "two_layer_ROfRho_with_db" which specifies the folder the database from MCCL is stored.  You can also edit the "OutputName" to specify the name of the folder the output results will be place.
3. Run MCCP with this new infile, e.g. type "mc_post infile=infile_PostProcessor_ROfRho_with_db.txt".  This will create a folder name using the "OutputName".  I used the default name "PostProcessor_ROfRho".
4. Edit the Matlab script "load_results_script.m" and modify "datanames" to be "PostProcessor_ROfRho" and run it using Matlab.  A plot of your results should be displayed.

## Using MCPP to vary mua values in any tissue region

