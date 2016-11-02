#Compiling and Installing
For now see, README.txt
We assume here that you added "/path/to/tumorcode/install/tc_install/bin" to your executable environmet variables.

#Quick tutorial -- simulation
## Vesselgenerator
To create your first Vesselnetwork system run the the following:

`submitVesselgeneration -t`
## Faketumor
Here we assume a simple tumor model for the sake of computational time. To get some information about hanling type:

`submitFakeTum`

Example Output:

***

omp num threads <- 1
usage: submitFakeTum [-h] tumParamSet [vesselFileNames [vesselFileNames ...]]
submitFakeTum: error: too few arguments

***
In the following line we provide the parameter set name "default", the hdf5 file with the vessel system stored and the path therein which is by default "vessels":

`submitFakeTum default vessels-q2d_mini_test_Pdefault-typeI-13x5L130-sample00.h5 vessels`
## Bulk tissue tumor
`submitBulkTissue`

Example Output:

***
omp num threads <- 1
usage: submitBulkTissue [-h] [-n]
                        tumParamSet [vesselFileNames [vesselFileNames ...]]
submitBulkTissue: error: too few arguments
***
`submitBulkTissue prez3 vessels-q2d_mini_test_Pdefault-typeI-13x5L130-sample00.h5`
##Extented oxygen model
`submitDetailedO2`

Example Output:

***
usage: submitDetailedO2 [-h] [-a] [-r] [--systemsize SYSTEMSIZE]
                        o2params [vesselFileNames [vesselFileNames ...]]
                        grp_pattern
submitDetailedO2: error: too few arguments
***

`submitDetailedO2 default vessels-q2d_mini_test_Pdefault-typeI-13x5L130-sample00.h5 vessels`
#Quick tutorial -- Visualization