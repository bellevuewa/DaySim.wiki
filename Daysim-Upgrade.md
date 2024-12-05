Daysim executables can be upgraded through visual studio compilers. Before the recompile, we need to sync our fork with upstream first. 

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
The daysim log file includes all available configuration variables. You can manually add any new configuration variables to `daysim_configuration_template.properties`.














