The [established Daysim customization procedure](https://github.com/RSGInc/DaySim/wiki/Region-Specific-Code) is lacking capability of further adjusting telecommute share in a specific region. To do that, one has to revise daysim's original code, and add additional variables to daysim's configuration file.  

Below are the steps. 

Step 1: read the [daysim telecommute](https://github.com/RSGInc/DaySim/wiki/Telecommute-Model) methodology.  

This wiki page documents important aspects of the telecommute model implemented in daysim. One should understand these aspects before making the code revision.  

Step 2: add the following variables to the daysim's configuration template file.  

WorkAtHome_OutsideofKingCountyCoefficient = -0.9  
WorkAtHome_InsideBKRCoefficient = 1  
WorkAtHome_RestofKingCountyCoefficient = 1  

They are the variables to be used to adjust telecommute share in specific region.  

Step 3: add the following code to `IndividualPersonDayPatternModel.RunWorkAtHomeModel()`. 

        /*
         The following code are added by Hu Dong, COB,
        */
        // homedist: 1+2: snohomish; 8: Tacoma; 9:kitsap north; 10:pierce; 11: W pierce
        int homedist = person.Household.ResidenceParcel.District;
        int homeOutsideOfKingCounty = (homedist == 1 || homedist == 2 || homedist == 8 || homedist == 9 || homedist == 10 || homedist == 11) ? 1 : 0;
        int workers_outsideofKing = (homeOutsideOfKingCounty == 1 && person.IsWorker) ? 1: 0;
        int homeInBKR = (homedist >= 61 && homedist <= 64) ? 1 : 0;
        int workers_inBKR = (homeInBKR == 1 && person.IsWorker) ? 1 : 0;
        int home_RestKing = (homedist == 60) ? 1 : 0;
        int workers_restKing = (home_RestKing == 1 && person.IsWorker) ? 1 : 0;

        alternative.AddUtilityTerm(20, Global.Configuration.WorkAtHome_OutsideofKingCountyCoefficient * workers_outsideofKing);
        alternative.AddUtilityTerm(20, Global.Configuration.WorkAtHome_InsideBKRCoefficient * workers_inBKR);
        alternative.AddUtilityTerm(20, Global.Configuration.WorkAtHome_RestofKingCountyCoefficient * workers_restKing);
        // End of COB addition

 Step 4: add the variables as attributes to `Daysim.Framework.Core.Configuration`.  
 
        // The following three coefficients were added by Hu Dong, COB, 7/31/2025
        [XmlAttribute]
        public double WorkAtHome_OutsideofKingCountyCoefficient { get; set; } = 0.0;
        [XmlAttribute]
        public double WorkAtHome_InsideBKRCoefficient { get; set; } = 0.0;
        [XmlAttribute]
        public double WorkAtHome_RestofKingCountyCoefficient { get; set; } = 0.0;
