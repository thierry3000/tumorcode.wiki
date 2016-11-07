# Vesselgenerator
To create your first Vesselnetwork system, we added a tutorial flag. Run the the following:

`submitVesselgeneration -t`

If everything is set up properly this will create the file `vessels-tutorialVessels-typeI-9x11L130-sample00.h5` which we need as input for the following simulations.

# Faketumor
Here we assume a simple tumor model for the sake of computational time. To get some information about handling type:

`submitFakeTum -h`

In the following line we calculate a fake tumor with the parameter set name "default". The parameters corresponding to this type of simulation can be found in the file `/py/krebsjobs/parameters/fakeTumorParams.py`

`submitFakeTum default vessels-tutorialVessels-typeI-9x11L130-sample00.h5`

will run the simulation an create an outputfile called `fakeTum-tutorialVessels-typeI-sample00-default.h5` 

# Bulk tissue tumor
Run `submitBulkTissue -h` to get help.

`submitBulkTissue bulktissue_tutorial vessels-tutorialVessels-typeI-9x11L130-sample00.h5`

will start the simulation. NOTE: on desktop PC this will take a few minutes. Analogously to the the fake tumor the parameterset 'bulktissue_tutorial' could be found in the file `/py/krebsjobs/parameters/tumorParameters.py`.

The outputfile `tumBulk-tutorialVessels-typeI-sample00-bulktissue_tutorial.h5` should be created afterwards.

#Extented oxygen model
Run `submitDetailedO2` to get help.

`submitDetailedO2 default vessels-q2d_mini_test_Pdefault-typeI-13x5L130-sample00.h5 vessels` 

will launch a simulation. Again parameters could be found and modified in `/py/krebsjobs/parameters/parameterSetsO2.py`. 

The outputfile `o2_vessels-tutorialVessels-typeI-9x11L130-sample00_default.h5` should be created.