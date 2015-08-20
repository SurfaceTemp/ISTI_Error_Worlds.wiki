Not have to repeat everything, this Wiki will assume that you are somewhat familiar with the ISTI-BAWG [benchmarking framework](http://surftempbenchmarking.blogspot.co.uk/2014/10/a-framework-for-benchmarking-of.html) and the [proposal for how the error worlds should look like](http://www2.meteo.uni-bonn.de/mitarbeiter/venema/internet/error_worlds_update.6.pdf). (Unfortunately the most recent proposal is both outdated and still contains comments (in colour), but it does give the basic idea.)

## Design considerations
The benchmark dataset is fairly large, especially for coding in R. Thus we aim at being able to read, implement inhomogeneities and write for one station at the time. How these inhomogeneities should look like should thus be be computed in advance.

It should be easy to change settings and introduce alternative methods to insert inhomogeneities. Thus we have introduced setting files, where this information can be stored separately from the code. These setting files are white space delimited text files with the setting name and the setting value. You can add any new setting name to a setting file and it will be known in code in the structure/list named "settings". For example, if you add the line to a setting file:
```
funkyBreaks  4
```
You will be able to use the variable settings$funkyBreaks and its value will be 4. No need to define the existence of funkyBreaks in the code itself.

## Structure of the code
The main function, _error_worlds_main()_, starts at the top level to define setting valid for all worlds (Section 1).

Then there is a loop over all worlds.

The settings for a specific world are read in Section 2. These settings are determined by a default setting file for all worlds and a setting file for this specific world, which can override any of the default settings. Later we will also have network specific setting files, which can override a world specific setting.

In Section 3 we define the world: determine the number of stations, their locations and so on.

Statistical properties that are valid for multiple stations, such a network-wide breaks or network average break frequencies, are computed in Section 4, before the breaks themselves are implemented in Section 5. 

In the (main) function of Section 5 one station is read and breaks are computed for this station. It produces
* a file with the series of the inserted inhomogeneities is produced, 
* a file with the inhomogeneous data, 
* as well as a files with the metadata (time and type of the inserted inhomogeneities) 
The latter to make the validation easier.

Once this data has been generated, the parts that should be open to the public will be transferred to a (not yet existing) sub-directory "benchmark" in the data directory. Also selections of smaller regions will be transferred to another directory to validate homogenization methods that can only homogenize regional networks. (To be done.)

## Directory structure
The basic structure of the "_data_" directory is shown below.

![Directory structure of the data directory.](http://www2.meteo.uni-bonn.de/mitarbeiter/venema/internet/ErrorWorlds_FlowChart_AUG2015.png)

The top directory depicted should be called "_data_" and the code directory should be in the same directory as the data directory is in so that the code can find the data in "../data/*".

The directory "_error_worlds_" contains subdirectories for every open and blind error worlds and a setting file with the default settings for all worlds. The subdirectories for the worlds contain setting files with different settings for this specific world and possibly setting files for specific networks.

Initially these directories should be empty except for the setting files, our code will fill these directories with the data of the error worlds.

If these directories or setting files do not exist, they will be initialised using the defaults found in the subdirectory "_error_worlds_" of the _code directory_. If you thus want to change settings that should be permanently present in our software you should change these default setting files in the code directory (and delete the ones in the data directory). If you want to play around with new settings you should change the setting files in the data directory.

(Or shall we change this? That setting files in the data directory are automatically overwritten by the default setting files and that you should thus always edit these setting files?)

The setting files for the worlds also specify which of the clean worlds (their sub-directories in the directory "_clean_worlds_") should be used used to generate a specific error world. This is the only setting your *need* to specify; the default setting file for all worlds has the value "dummy".

To generate the inhomogeneities we sometimes need more information on the stations (urbanity) or model run (insolation, wind, etc.). This data can be found in the directory "_external_data_".