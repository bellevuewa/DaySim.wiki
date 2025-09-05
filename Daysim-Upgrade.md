Daysim executables can be updated using visual studio compilers. Before recompiling, ensure that your fork is synchronized with the remote repository.  

Error:  
![image](https://github.com/user-attachments/assets/1d43f061-bc70-47af-ac31-833117e1f968)

Fix:  
1.	Open the solution file in Visual Studio Community 2022.  
2.	Right click on the solution and select the option “Manage NuGet packages for Solution”.  
a.	This will open a window listing all the NuGet packages that the solution uses.  
b.	Click on “Updates” and update all the packages for which the latest versions are available.  

## Daysim Versions
In newer version, there is an option `-v` to show the commit hash tag.  
`daysim -v`  

## New Daysim Configuration Variables
The daysim log file lists all available configuration variables. Daysim log file, by default, is saved in `outputs` folder. The file name starts withs `run_` followed by a timestamp. To include new configuration variables, you can manually add them to the `daysim_configuration_template.properties` file.


## Value of Time Update

attribute name | after V4 | before V4
---------------|----------|-----------
VotVeryLowLow | 18.11 | 13.07
VotLowMedium  | 36.22 | 26.14
VotMediumHigh | 45.27 | 32.67
VotHighVeryHigh | 60.37 | 43.56

The attributes are defined in `daysim_configuration_template.properties` file.











