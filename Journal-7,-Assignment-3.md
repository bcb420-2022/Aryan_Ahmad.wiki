# Objective

To fix issues that were created in assignment 1 and 2, and to use those results to 

# Procedure

### Fixing Data from A1 and A2

1. Plot MDS Plot
2. Clearly seperate based on x value
```
control <- colnames(mdsplot$distance.matrix.squared)[which(mdsplot$x<0)]
case <- colnames(mdsplot$distance.matrix.squared)[which(mdsplot$x>=0)]

```
3. Combine Control and Case into one dataframe
```
controlType <- rep(c("control"), times = length(control))
df1 <- data.frame(Name = control, Type= controlType)
caseType <- rep(c("case"), times = length(case))
df2 <- data.frame(Name = case, Type= caseType)
final <- rbind(df1,df2)
``` 
4. Run Threshold analysis in A2, and get ranked file

### Non-Threshold Gene set Enrichment Analysis

1. Open GSEA Application
2. Import Bader dataset and Ranked file from A2 
3. Run with same specifications as GSEA homework assignment - 15 min, 200 max
4. Interpret positive and negative results

### Visualize your Gene set Enrichment Analysis in Cytoscape

1. Open Cytoscape
2. Install AutoAnnotate and Enrichment Map
3. Import GSEA results output folder, and run with default values
4. Use AutoAnnotate to add annotations, and manual add a legend
5. Convert to Grid Layout
6. For Theme network, use AutoAnnotate but change the style and collapse nodes for a more general overview. 
7. For Post Analysis, add the approved drugs from Baderlab.
8. Convert to Theme Network


# Results

I was able to successfully create network graphs and able to properly use GSEA to analyze my results. This assignment went much smoother than any previous one - because I had to put in extra work to change the given dataset into allowing a control and case and assigning numbers based on that. Due to that, I could clearly see where my results made sense! One of the main issues I had was with annotation, until I found an application called AutoAnnotate that made it very simple for format all annotations, because grouping before was very tedious and time consuming. Unfortunately, I had to manually make the legend, which was quite a lot of work due to the high number of groups. 

# Conclusions

My mistake was realizing too late after assignment 2 that I had to change the given dataset, and run through A1 and A2 over again. Although time consuming, it lead to proper, real results that I could interpret and connect to my original paper. Unfortunately, basically doing A1 and A2 over again caused me to submit this assignment late - however I preferred to submit it late with proper results, than submitting it on time with the improper dataset

# References

```
AutoAnnotate Cytoscape App 1.3 — AutoAnnotate 1.3 documentation. (n.d.). Retrieved April 7, 2022, from Readthedocs.io website: https://autoannotate.readthedocs.io/en/latest/

GSEA. (n.d.). Retrieved April 7, 2022, from Gsea-msigdb.org website: https://www.gsea-msigdb.org/gsea/index.jsp

Index of /EM_Genesets/April_01_2022. (n.d.). Retrieved April 7, 2022, from Baderlab.org website: http://download.baderlab.org/EM_Genesets/April_01_2022/

```