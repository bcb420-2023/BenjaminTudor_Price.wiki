# Activity Name

## Objective
**insert objective here**

## Time Estimate
* Estimated Time Required: 12 hrs
* Actual Time Required:
* Start Date: Mar 12th
* Finish Date:

## To-Do
PART 1: Conduct differential expression analysis with your normalized expression set from Assignment #1. Define your model design to be used to calculate differential expression - revisit your MDS plot from Assignment #1 to demonstrate your choice of factors in your model.

- Calculate p-values for each of the genes in your expression set. How many genes were significantly differentially expressed? What thresholds did you use and why?
- Multiple hypothesis testing - correct your p-values using a multiple hypothesis correction method. Which method did you use? And Why? How many genes passed correction?
- Show the amount of differentially expressed genes using an MA Plot or a Volcano plot. Highlight genes of interest.
- Visualize your top hits using a heatmap. Do you conditions cluster together? Explain why or why not.
- Make sure all your figures have proper heading and labels. Every figure included in the report should have a detailed figure legend

PART 2: With your significantly up-regulated and down-regulated set of genes run a thresholded gene set enrichment analysis

- Which method did you choose and why?
- What annotation data did you use and why? What version of the annotation are you using?
- How many genesets were returned with what thresholds?
- Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated differentially expressed genes separately)?
- Present your results with the use of tables and screenshots. All figures should have appropriate figure legends.
- If using figures create a figures directory in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.

## Progress
**interesting observations, or things you'd like to remember. if writing code, include reproducible procedures.**
- OK! Here we go!
- Going to reuse normalisation code from A1.
- Decided to export data from A1 as CSV instead.
- Not sure what I'm looking for with each MHT correction method.
- Not sure whether to use limma or edgeR. I know that glms produce (generally) better fits so I'm tempted to do edgeR.
- Limma seems easier so I'm going to do that.
- BH or the  Benjamini and Hochberg method seems to be the most popular - going to use that. I may choose a more stringent method later given the number of hits I'm getting.


## Conclusion and outlook

**What did you learn, what would you do differently next time.**

