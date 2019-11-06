[Daysim](https://github.com/RSGInc/DaySim), developed by RSG, Inc, is used in [BKRCast](https://github.com/bellevuewa/BKRCast) as the activity simulator. In this fork, the only thing we customized is the BKR.dll module.  

Check [Region Specific Code](https://github.com/RSGInc/DaySim/wiki/Region-Specific-Code) for additional information from the Daysim developer.  

The following modules have been customized. Additional utilities have been added to the choice models below. These additional utilities make certain choice models more or less attractive.  
* Other_Home_Based_Tour_Mode_Choice
* Other_Tour_Destination_Choice
* School_Tour_Mode_Choice
* Work_Location_Choice
* Work_Tour_Mode_Choice

BKRDistrict, a TAZ attribute, divides the modeling area (PSRC region) into multiple districts. The BKRDistrict definition can be found [here](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System/taz-jurisdiction-subarea-and-other-districts). BKRDistrict is used in choice model customization to adjust flows between BKRDistricts.  

If a variable is missing from F12 file, it means this variable is not in use. It is equivalent to set its coefficient value to zero.  

BKR.dll incorporates all customizations developed in PSRC.dll. 

## Other_Home_Based_Tour_Mode_Choice
## School_Tour_Mode_Choice
## Work_Tour_Mode_Choice

The customization will add additional utility to bus (light rail, commute rail and ferry not included), if coefficients of the district specific variables are set to non-zero. District specific variables are available for origin and destination. Customization for the three modules are carried over from SoundCast.  
Variables are saved in OtherHomeBasedTourModeModel.F12, or SchoolTourModeModel.F12, or WorkTourModeModel.F12

BKRDistrict ID| Descritioin|Origin Specific Variable | Destination Specific Variable
--------------|------------|-------------------------|-------------------------------
1|Most Snohomish county (excluded 2)  | 201 | 301 
2|Everett, Mukilteo, Lynnwood, Edmonds| 202 | 302 
3|North Seattle                       | 203 | 303
4|Seattle downtown                    | 204 | 304
5|South Seattle                       | 205 | 305
7|South King county                   | 207 | 307
8|Tacoma                              | 208 | 308
9|Kitsap county north                 | 209 | 309
10|Pierce county                      | 210 | 310  
11|West Pierce county                 | 211 | 311
60|Other King county                  | 206 | 306
61|Bellevue (Downtown excluded)       | 206 | 306
62|Bellevue Downtown                  | 206 | 306
63|Kirkland                           | 206 | 306
64|Redmond                            | 206 | 306
65|Other eastside area                | 206 | 306

## Other_Tour_Destination_Choice
Modify coefficients below in OtherTourDestinationModel.F12 to add additional utility to the other tour destination choic(Make it more attractive). 

Variable    |Coeff Default Value | Description
------------|--------------------|------------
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
125|2.0|From outside of Bellevue downtown to Bellevue Square


## Work_Location_Choice
Modify the coefficients below in WorkLocationModel.F12 to add additional utility to the work location choice.  

Variable    | Coeff Default Value | Description
------------|---------------|------------
49|-4.0|Live in Kitsap county, work not in Kitsap county
91|0|Live in eastside, work in eastside
92|0|Live in Tacoma, work in Kitsap county
93|0|Live in Everett/Lynnwood (BKRDistrict 2), work in Everett/Lynnwood (BKRDistrict 2) 
94|0|Live in Seattle (BKRDistrict 5), work in eastside (BKRDistrict >= 60)
95|0|Live in west Pierce county, work in TRPC region
96|0|Live in Tacoma and S Seattle, work in Seattle CBD
97|0|Live in Kitsap county, work in TRPC region
99|0|Live in eastside, work in Seattle CBD
100|0|Live in Kitsap county, work in Seattle CBD
101|0|Destined to Bellevue downtown






