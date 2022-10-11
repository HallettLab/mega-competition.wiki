# Data Cleaning Checklist

## Processing Data
### Round 1
* Standardize columns!
* Change the names of the following columns: 
* * unique -> unique.ID
* * 'complete?' -> complete.sample
* Final columns at this step should be: block, plot, sub, bkgrd, dens, phyto, phyto.n.indiv, phyto.unique, complete.sample, total.biomass.g, biomass.no.seed.g, inflor.g, seed.num, flower.num, total.stem.length.mm, empty.flower.num, pod.num, glume.num, seeds.present, scale.ID, process.notes, census.notes,unique.ID

### Round 2
* Remove leading and trailing white spaces!
* Add a treatment column with D for drought and C for control
* Standardize capitalization of **phyto.unique** column to all caps.
* Standardize capitalization of **complete.** column to all caps
* Standardize capitalization of **scale.ID** column to all caps
* Remove plot numbers above 42 (gets rid of trifolium subexperiment phytos for BRHO, PLER, THIR, and TWIL)
* Remove VIVI backgrounds
* Final columns present in this round: 
* * treatment, block, plot, sub, bkgrd, dens, phyto, phyto.n.indiv, phyto.unique, complete.sample, total.biomass.g, biomass.no.seed.g, inflor.g, seed.num, flower.num, total.stem.length.mm, empty.flower.num, pod.num, glume.num, seeds.present, scale.ID, process.notes, census.notes, unique.ID

### Round 3
* Filter out missing phytos and incomplete samples
* * Add these to data cleaning notes spreadsheet
* * Also remove samples where **'complete?'** column is empty. Physically check these samples before adding back in.
* If both scales A, E, & F were used, round the weights to 3 decimal places
* Put everything in terms of per-capita!!


### Collections Data Notes
* Standardize capitalization of phyto.uniques to all caps
* Remove VIVI backgrounds
* Filter for phyto.n.indiv > 0 
* ERBO backgrounds can sometimes be used as controls. Rather than filtering ERBO bgs out, use the phyto.n.indiv > 0 and this should prevent loss of ERBO used for controls.
* changing the column names of: 
* * unique -> unique.ID
* Fill in the neighborhood column - some values are not filled in, especially phyto.uniques.
* Check for spaces in the bkgrd and phyto columns. These are currently kicking up a lot of issues with merging collections and processing data.
* Change all control bkgrd.n.indiv values to NA (some are 0)
* Spaces in phyto.uniques are causing lots of merge problems too.

### Merging the two: 
* Watch out for duplicate values (found 1 in processing data that had duplicated ID info (block, plot, sub, bkgrd, dens, phyto, phyto.unique)) 
* unique column missing all values or some values.
* Use antijoin to check which rows are not shared between the cleaned processing data and the censusing data. Make sure this aligns with the samples that were removed for a reason (i.e. incomplete) and that we are not missing any samples that we think should be processed
* Check that phyto numbers match up

### Allometric Data Notes
* add treatment column, or standardize how treatment is represented.
* Round to the 3rd decimal place for samples that were processed using scale A

### Using & checking the allometric relationships

* Check that the distribution of the samples used for allometry is similar to the distribution of all samples. Make sure to do this using, again, PER CAPITA measures.
* Do drought and control separately. At this point we should make sure we have 20 samples each of drought and control.
* Check the range of the allometric relationship - does it cover the range that the samples cover?

# Questions
* Do we want to calculate the seed output all in one manner? i.e. for samples that have seeds counted but not the allometric characteristic measured, should we go back and measure the allometric characteristic? This might ensure that we consistently measure seed output on samples
* How are we planning to handle veg phytos?

