# Monte Carlo Post-Processor (MCPP)

The Monte Carlo Post-Processor (MCPP) comes bundled with the Monte Carlo Command Line Application (MCCL) download (see Downloads link on right hand panel).  The MCPP is used to post-process a baseline MCCL simulation and generate results quickly without running another simulation.  Pertinent information for each photon from the baseline simulation is stored in a database then retrieved by the MCPP to provide detector results. The MCPP is useful:
1. when you would like to change detector bin sizes and regenerate the results,
2. to generate results for various mua values in the tissue using Beer's law, and
3. to run perturbation Monte Carlo.
More information about these items is described below.  The MCCL download includes MCPP sample input files, infile_PostProcessor_xxx.txt. 

## General MCPP Description

The main advantage of using MCPP is to generate detector results quickly once an initial baseline simulation has been executed.  If the source and tissue definitions are fixed in your model, then a large number of photons can be simulated and pertinent information for each photon (e.g. path lengths and number of collisions within each tissue region) can be stored in a database.  Then the MCPP can read the database and generate detector results very efficiently at a computational cost much less than the time of the baseline simulation. 

This would be useful, for example, when you'd like to generate detector results and are unsure where to place your detectors spatially, angularly or temporally.  After running the baseline simulation, you can run the MCPP and specify detector inputs with various spatial, angular or temporal bin sizes and determine which specifications provide the smallest error.

To generate the database:
1. Copy the sample MCCL infile "infile_two_layer_ROfRho_with_db.txt" to a file name of your choice.  This will save your edits in case you happen to run geninfiles again and overwrite the file. This infile provides a template of how to generate the baseline database.  
2. Edit the new infile.  In the "Options" section of the infile, under "Databases", a "DiffuseReflectance" database is shown.  The "DiffuseReflectance" option is specified if diffuse reflectance type detectors are needed (for diffuse transmittance detectors "DiffuseTransmittance" would be used, for specular reflectance "SpecularReflectance" would be used). Add any reflectance detectors as you would normally (see "Editing infile" on right side panel for more information).
3. Run MCCL with this infile (e.g. type "mc infile=infile_two_layer_ROfRho_with_db.txt").  A folder is created named "two_layer_ROfRho_with_db" and within this folder a database "DiffuseReflectanceDatabase" and information file "DiffuseReflectanceDatabase.txt" are created.  

To post-process the information in the database:
1. Run the option "geninfiles" using the MCPP, e.g. type "mc_post geninfiles".  This will generate sample MCPP infiles.
2. Copy the sample infile "infile_PostProcessor_ROfRho.txt" to a name of your choice, e.g. "infile_PostProcessor_ROfRho_with_db.txt".  This will save your edits in case you happen to run geninfiles again and overwrite the file.  Edit the new infile and specify the "InputFolder" to be "two_layer_ROfRho_with_db" and "DatabaseSimulationInputFilename" to be "two_layer_ROfRho_with_db" which specifies the folder the database from MCCL is stored.  You can also edit the "OutputName" to specify the name of the folder the output results will be place.
3. Run MCCP with this new infile, e.g. type "mc_post infile=infile_PostProcessor_ROfRho_with_db.txt".  This will create a folder name using the "OutputName".  I used the default name "PostProcessor_ROfRho".
4. Edit the Matlab script "load_results_script.m" and modify "datanames" to be "PostProcessor_ROfRho" and run it using Matlab.  A plot of your results should be displayed.

## Using MCPP to vary mua values in any tissue region

One of the more powerful capabilities of the MCPP is to provide detector results for tissue definitions with varying mua values.  To run the baseline simulation the infile "Options" specification of "AbsorptionWeightingType" **must** be set to "Continuous".