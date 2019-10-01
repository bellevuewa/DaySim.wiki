[Daysim](https://github.com/RSGInc/DaySim), developed by RSG, Inc, is used in [BKRCast](https://github.com/bellevuewa/BKRCast) as the activity simulator. In this fork, the only thing we customized is the BKR.dll module.  

Check [Region Specific Code](https://github.com/RSGInc/DaySim/wiki/Region-Specific-Code) for additional information from the Daysim developer.  

The following modules have been customized. That means we can make a certain choice more attractive by increase its coefficient value.  
* Other_Home_Based_Tour_Mode_Choice
* Other_Tour_Destination_Choice
* School_Tour_Mode_Choice
* Work_Location_Choice
* Work_Tour_Mode_Choice

If a coefficient is missing from F12 file, it means this coefficient is not in use. It is equivalent to set its value to zero.  


## Other_Home_Based_Tour_Mode_Choice
OtherHomeBasedTourModeModel.F12

## Other_Tour_Destination_Choice
OtherTourDestinationModel.F12

Coefficient | Default Value | Description
------------|---------------|------------
115|0|
116|0|
117|0|
118|0|
119|0|
120|0|
121|0|
122|0|
123|0|
124|0|
125|0|
## School_Tour_Mode_Choice
SchoolTourModeModel.F12

## Work_Location_Choice
WorkLocationModel.F12

## Work_Tour_Mode_Choice
WorkTourModeModel.F12





