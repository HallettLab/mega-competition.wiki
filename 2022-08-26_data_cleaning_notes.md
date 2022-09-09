## Data Cleaning

### Processing Data Notes
* trifolium subexperiment phytos are still in a dataframe.
* standardizing capitalization of phyto.uniques to all caps
* standardizing capitalization of 'complete?' column to all caps
* standardizing capitalization of scale.ID column to all caps
* filter out incomplete samples and missing phytos
* removing empty, unused columns (such as biomass.no.seed.g)
* changing the column names of: 
* * unique -> unique.ID
* * 'complete?' -> complete.sample
* unique column missing all values or some values.
*** scales A & E have different number of decimal places; need to round to just 3 decimal places.**
* Add a column for treatment: treatment = "C" or "D"

### Collections Data Notes
* standardizing capitalization of phyto.uniques to all caps
* changing the column names of: 
* * unique -> unique.ID
* Change all control bkgrd.n.indiv values to NA (some are 0)
* Fill in the neighborhood column - some values are not filled in, especially phyto.uniques. 

### Merging the two: 
* Check that phyto numbers match up

### Allometric Data Notes
* add treatment column, or standardize how treatment is represented.
* Round to the 3rd decimal place for samples that were processed using scale A

### Using & checking the allometric relationships
* Make sure to put everything in terms of per-capita!!
* Check that the distribution of the samples used for allometry is similar to the distribution of all samples. Make sure to do this using, again, PER CAPITA measures.
* Do drought and control separately. At this point we should make sure we have 20 samples each of drought and control.
* Check the range of the allometric relationship - does it cover the range that the samples cover?