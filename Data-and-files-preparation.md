Four files are necessary for input to BATMAN. 

(1) NMRData.txt -- filename can be different. It is a tabulated text file with the 1st column as ppm and the rest columns as spectra.

(2) batmanOptions.txt -- filename must be exactly the same. This file can be modified according to the need before being uploading to the Galaxy.

(3) multi_data_user.csv -- filename must be exactly the same. This file can be modified according to the need before being uploading to the Galaxy. This file provides the characteristics of each metabolite at each ppm. The names of listed metabolites must be as same as the names list in the file described in (4). 

*NOTE: This file has already provided some listed metabolites. More metabolites can be found in multi_data.csv. Copy from multi_data.csv into multi_data_user.csv as needed, also check with HMDB.

(4) metabolitesList.csv -- filename must be exactly the same. This file provides the list of targeted metabolites.