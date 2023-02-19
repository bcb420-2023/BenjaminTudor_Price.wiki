# Assignment 1

## Objective
**Find and filter a dataset from GEO.**

## Time Estimate
* Estimated Time Required:16 hrs
* Actual Time Required:
* Start Date: Feb 16th 2023
* Finish Date:

## To-Do
**outline of subtasks required to finish this task**
- Get familiar with navigating GEO through the GEOmetadb package.
- Browse datasets until I find one I'm happy with.
- Make post on A1 page to make sure Dr. Isserlan thinks it's ok.

## Data Filtering To-Do
- Read Paper.
- Get familiar with structure of Data.
- Re-format data into something that makes sense to me.
- Check for duplicated sequences.
- prune extremely rare reads (see week 4 slides for code).
- Visualise distribution of reads.

## Progress
- I'm looking for a plant RNAseq dataset that has some relevance to synthetic biology.
- Taking a look at the RMD tips.
- Failed to get metadatabase.

````{r}
if (!requireNamespace("BiocManager"))
    install.packages("BiocManager", quietly=TRUE)

if (!requireNamespace("GEOmetadb"))
    BiocManager::install("GEOmetadb", quietly=TRUE)

library("GEOmetadb")

# If we haven't already got GEO metadata, pull it.
if(!file.exists('GEOmetadb.sqlite')) getSQLiteFile()

````

- Checked forms - looks like it's an issue with the version of R and/or GEOmetadb I'm using. Going to manually unzip folder at the link


## Conclusion and outlook

**What did you learn, what would you do differently next time.**

