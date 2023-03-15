# Assignment 1

## Objective
**Find and filter a dataset from GEO.**

## Time Estimate
* Estimated Time Required:16 hrs
* Actual Time Required: 24 hrs
* Start Date: Feb 16th 2023
* Finish Date: Feb 22nd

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

- Checked forms - looks like it's an issue with the version of R and/or GEOmetadb I'm using. Going to manually unzip folder at the link.
- Successfully installed. Starting to try and navigate it using SQL.
- I feel like I need to learn some SQL. Taking a detour to get to know the basics.

```
**select** - used to choose columns from data.
**from** - specifies source database(s).
**where** - only include rows that match conditionals.

some conditionals:
height **between** x and y
name **like** 'T_m" or **like** '%arabidopsis%'
weight **>=** 10
species **in** ('Human', 'Mouse')
weight **is** not null

**order by** - orders the entries based on their values. Add **desc** to invert order.

**join** - combine tables, merging rows that have the same entry for some column.

```

- I've constructed a SQL command to pull the datasets I'm interested in but it appears that my GEOmetadb file is out of date. It has 30000 less entries that GEO itself and that latest entry was in 2021.
``` 
# View most recent additions to databse.
results <- dbGetQuery(con,'select title, submission_date from gse order by submission_date desc')
print("Most Recent Series:")
knitr::kable(head(results[,]), format = "html")
```
Gives:

title | submission_date
-- | --
Genes expression during stem growth of Populus alba x Populus tremula var. glandulosa | 2021-10-28
Immunomagnetic B cell isolation as a tool to study blood cell subsets and enrich B cell transcripts | 2021-10-28
A virus-specific monocyte inflammatory phenotype is induced by SARS-CoV2 at the immune-epithelial interface | 2021-10-27
Transcriptome analysis of Arabidopsis low molecular weight protein phosphatase mutant aph in response to Abscisic acid | 2021-10-27
Type I CRISPR-Cas provides robust immunity but incomplete attenuation of phage-induced cellular stress | 2021-10-27
Expression factors for oxalate stimulation in HEK293T cells | 2021-10-27


- Going to look into ways to get a more up to date file.
- I think that being limited to 2021 is ok - still lots of series to choose from.
- Have gone through about 20 series that I'd be interested in looking into. Many had too few replicates or were likely to be fairly uninteresting characteristics.
- I've found a paper that investigates the effects of light exposure on various mutants. Seems very cool.
- Just finished reading paper. It's fairly complicated and I've already read about 6 papers today so I think I'm going to have to come back to it to fully understand their objectives.
- Starting to parse and filter data.
- Wondering if RPKM is the right way to  do it given that they performed poly-a amplification?
- Yes. It is. Thought RPKM took into account length of transcripts - which it does not.
- Found a bunch of counts that were NA - I'm assuming this means that there were no reads that aligned with these transcripts and we can prune them.
- Checked that my pipeline isn't introducing the NAs - they're in the original file.
- There are also a RNAs with all 0 counts? Wonder why some are NA and some are 0. Weird.
- I'm going to remove all of the RNAs that only have NA counts and those with low counts (according to the criterion described in the edgeR package).
- Now, onto choosing a normalization technique. Below are their methods, which will allow us to formulate reasonable assumptions about our dataset.  

Method Descriptor | Description
-- | --
Growth protocol | Stratified seeds were irradiated with white-light at 21 ºC for 3 h to induce germination and grown in darkness or continuous white light (13 µmol·m-2·s-1) at 21 ºC for 3 days before harvest.
Extracted molecule | polyA RNA
Extraction protocol | Total RNA (1 µg) was extracted from whole Arabidopsis seedlings using the innuPREP Plant RNA kit (Analytik Jena BioSolutions).RNA libraries were prepared for sequencing using standard Illumina protocols
Library strategy | RNA-Seq
Library source | transcriptomic
Library selection | cDNA
Instrument model | Illumina HiSeq 2500



- Since these are poly-A amplified, we shouldn't need to account for the transcript length in our normalization. 
- Since the experimenters ensured that 1μg of RNA was extracted, we can treat our counts as being drawn from a distribution that assigns each mRNA a probability of being drawn equal to its relative abundance among all mRNA molecules in the Arabidopsis.
- I've found a cooler dataset that I think I'd rather work on for the future projects, but I've put a lot of work into exploring and filtering this one so I think I'm going to submit the current one and then maybe work on the other for the later assignments.










## Conclusion and outlook

**What did you learn, what would you do differently next time.**

Add headers and figure descriptor.

