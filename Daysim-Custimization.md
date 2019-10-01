[Daysim](https://github.com/RSGInc/DaySim), developed by RSG, Inc, is used in [BKRCast](https://github.com/bellevuewa/BKRCast) as the activity simulator. In this fork, the only thing we customized is the BKR.dll module.  

Check [Region Specific Code](https://github.com/RSGInc/DaySim/wiki/Region-Specific-Code) for additional information from the Daysim developer.  

The following modules have been customized. That means we can make a certain choice more attractive by increase its coefficient value.  
* Other_Home_Based_Tour_Mode_Choice
* Other_Tour_Destination_Choice
* School_Tour_Mode_Choice
* Work_Location_Choice
* Work_Tour_Mode_Choice

BKRDistrict is used in choice model customization. The BKRDistrict definition can be found [here](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System/_edit#taz-jurisdiction-subarea-and-other-districts).  

If a coefficient is missing from F12 file, it means this coefficient is not in use. It is equivalent to set its value to zero.  


## Other_Home_Based_Tour_Mode_Choice
OtherHomeBasedTourModeModel.F12

## Other_Tour_Destination_Choice
Modify coefficients below in OtherTourDestinationModel.F12 to add additional utility to the choice model (Make it more attractive). 

Coefficient | Default Value | Description
------------|---------------|------------
115|0|From eastside to Seattle CBD
116|0|From Kitsap county to TRPC region
117|0|From Tacoma to Kitsap county
118|0|From Kitsap county to outside
119|0|From Tacoma to Seattle CBD
120|0|Shopping trips with auto mode (SOV/LOV/HOV), from outside of Bellevue downtown to Bellevue downtown
121|0|Meal trips with auto mode (SOV/LOV/HOV), from outside of Bellevue downtown to Bellevue downtown
122|0|Personal business trips with auto mode (SOV/LOV/HOV), from outside of Bellevue downtown to Bellevue downtown
123|0|Social trips with auto mode (SOV/LOV/HOV), from outside of Bellevue downtown to Bellevue downtown
124|0|Escort trips with auto mode (SOV/LOV/HOV), from outside of Bellevue downtown to Bellevue downtown
125|0|From outside of Bellevue downtown to Bellevue Square

## School_Tour_Mode_Choice
SchoolTourModeModel.F12

## Work_Location_Choice
WorkLocationModel.F12

## Work_Tour_Mode_Choice
WorkTourModeModel.F12





