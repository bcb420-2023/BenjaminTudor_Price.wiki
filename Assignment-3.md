# Assignment 3

## Objective

Complete non-thresholded analysis of datasets and visualise pathways in cytoscape.

## Time Estimate
* Estimated Time Required: 12 hrs
* Actual Time Required:
* Start Date: Wed Apr 5th
* Finish Date:

## To-Do
### NT GSEA

Conduct non-thresholded gene set enrichment analysis using the ranked set of genes from Assignment #2.

1. What method did you use? What genesets did you use? Make sure to specify versions and cite your methods.

2. Summarize your enrichment results.

3. How do these results compare to the results from the thresholded analysis in Assignment #2. Compare qualitatively. Is this a straight forward comparison? Why or why not?

### Cytoscape Visualisation

Using your results from your non-thresholded gene set enrichment analysis visualize your results in Cytoscape.

1. Create an enrichment map - how many nodes and how many edges in the resulting map? What thresholds were used to create this map? Make sure to record all thresholds. Include a screenshot of your network prior to manual layout.

2. Annotate your network - what parameters did you use to annotate the network. If you are using the default parameters make sure to list them as well.

3. Make a publication ready figure - include this figure with proper legends in your notebook.

4. Collapse your network to a theme network. What are the major themes present in this analysis? Do they fit with the model? Are there any novel pathways or themes?

- Present your results with the use of tables and screenshots. All figures should have appropriate figure legends.
- If using figures create a figures directory in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.



## Progress


### Non-thresholded Gene set enrichment analysis

- Used some of my code from A2 to generate a *.rnk file.

- I've found a pathway gene set on plat GSAD http://systemsbiology.cau.edu.cn/PlantGSEAv2/browse.php.
- Not in the right format <1 hours of browsing internet ensures>
- Found out that you can download gene sets directly from g:Profiler.
- Downloaded all Biological process annotations from g:Profiler for Arabidopsis thaliana.
- Realized I din't apply -log to p values in rank file. Fixing...
- OK! Analysis complete.

### Genetic Dark Matter Characterisation
- Ran into a whole bunch of problems.
- Much of the dark matter detected is annotated when I google it - not sure why.
- Trying to find OFFICAL gene names, which I presume are what TAIR uses.
- Annoyingly, none of the TAIR database packages store the official gene name.
- I have concluded that science is anarchic and that there are no official gene names - only vibes.
- Fixed by searching using ALL gene names in addition to the locus ID.
- Still many are annotated...
- All of the remaining genes that are annotated are annotated via electronic annotations!!
- Not going to include the electronic annotations - they do explain much of the dark matter though, but likely at a lower quality.


## Solutions

### Non-thresholded Gene set enrichment analysis

1. I used GSEA V-4.3.2 to test my ranked genes for enrichment to the GOBP database (BioMart releases/2022-12-04).
<img width="852" alt="Screenshot 2023-04-07 at 6 39 18 PM" src="https://user-images.githubusercontent.com/67123247/230687327-d0024d77-de2a-4405-9bfb-441d9bbc933f.png">

2. 


## Conclusion and outlook

**What did you learn, what would you do differently next time.**

