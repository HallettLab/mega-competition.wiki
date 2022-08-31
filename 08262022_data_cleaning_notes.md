## Processing Data Cleaning

Common changes: 
* standardizing capitalization of phyto.uniques to all caps
* standardizing capitalization of 'complete?' column to all caps
* standardizing capitalization of scale.ID column to all caps
* currently filtering out incomplete samples and missing phytos
* removing empty, unused columns (such as biomass.no.seed.g)
* changing the column names of: 
* * unique -> unique.ID
* * 'complete?' -> complete.sample

Current Issues: 
* Scale A and Scale E have different decimal places. E goes to 3 digits and A goes to 4. Since both scales were used for the same species, how will we reconcile this difference -- can we just round numbers from scale A to 3 digits?