# Data Cleaning Checklist

## Processing Data
* For BRHO, PLER, THIR, and TWIL: trifolium subexperiment phytos are still in the data frame, remove these.
* Standardize capitalization of **phyto.unique** column to all caps.
* Standardize capitalization of **'complete?'** column to all caps
* Standardize capitalization of **scale.ID** column to all caps
* Filter out missing phytos and incomplete samples
* * Add these to data cleaning notes spreadsheet
* * Also remove samples where **'complete?'** column is empty. Physically check these samples before adding back in.
* Remove empty, unused columns (such as biomass.no.seed.g)
* Change the names of the following columns: 
* * unique -> unique.ID
* * 'complete?' -> complete.sample
* unique column missing all values or some values.
* If both scales A & E were used, round the weights to 3 decimal places
* Add a column for treatment: treatment = "C" or "D"

### Collections Data Notes
* Standardize capitalization of phyto.uniques to all caps
* Remove VIVI backgrounds
* Filter for phyto.n.indiv > 0 
* ERBO backgrounds can sometimes be used as controls. Rather than filtering ERBO bgs out, use the phyto.n.indiv > 0 and this should prevent loss of ERBO used for controls.
* changing the column names of: 
* * unique -> unique.ID
* Change all control bkgrd.n.indiv values to NA (some are 0)
* Fill in the neighborhood column - some values are not filled in, especially phyto.uniques. 

### Merging the two: 
* Use antijoin to check which rows are not shared between the cleaned processing data and the censusing data. Make sure this aligns with the samples that were removed for a reason (i.e. incomplete) and that we are not missing any samples that we think should be processed
* Check that phyto numbers match up

### Allometric Data Notes
* add treatment column, or standardize how treatment is represented.
* Round to the 3rd decimal place for samples that were processed using scale A

### Using & checking the allometric relationships
* Make sure to put everything in terms of per-capita!!
* Check that the distribution of the samples used for allometry is similar to the distribution of all samples. Make sure to do this using, again, PER CAPITA measures.
* Do drought and control separately. At this point we should make sure we have 20 samples each of drought and control.
* Check the range of the allometric relationship - does it cover the range that the samples cover?

# Questions
* Do we want to calculate the seed output all in one manner? i.e. for samples that have seeds counted but not the allometric characteristic measured, should we go back and measure the allometric characteristic? This might ensure that we consistently measure seed output on samples
* How are we planning to handle veg phytos?

