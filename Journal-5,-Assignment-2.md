# Objective

Our objective is to rank our genes by analyzing and performing differential expression on them. 

# Procedure

### Differential Gene Expression
1. Load in Normalized Data
2. Create Samples from column sums of normalized data
3. Create and fit a data matrix via limma
4. Compute P-Values using Empirical Bayes
5. Adjust P-Values by Multiple Hypothesis Testing
   * By getting topfits
   * 2 csv files of up and down-regulated genes can also be outputted
6. Create a volcano plot
   1. Create 2 dataframes of logFc and -log10(adjusted p value)
   2. Merge and plot the dataframe, making sure colours are distinctly different
7. Create a Heatmap
   1. Create a Heatmap Matrix
   2. Use the current matrix to create a new Heatmap Matrix by using adjusted values
   3. Plot 

### Threshold Over-Representation Analysis

1. Combine the list of up and down-regulated genes
2. Paste onto the g:profiler website
   * Data: GO biological process, Reactome, Wiki pathways
   * Significance Threshold: Benjamini-Hochberg
3. Run and get detailed data from each dataset
4. Repeat steps 1-3 for only up-regulated genes, and only down-regulated genes

# Results

Overall, our results were clear and everything seemed to work. However, I did run into many issues especially with the heatmap. With the heatmap, I was occasionally seeing this:

![Screen Shot 2022-03-16 at 4 28 09 PM](https://user-images.githubusercontent.com/42189987/158702815-292e3228-5d48-40fd-a921-af36f05b9eca.png)

However, after restarting the R system, it went away and the proper heatmap began to show. This issue kept persisting randomly - which is why I made sure to include a screenshot of the actual heatmap. 

Another issue was with the data from the study - it did not contain anything separating patients from control groups or anything like that. This was one main reason why my initial data matrix and fitting may not have gone to plan, as the things learned in class was related to control groups and such. Based on this, our adjusted number of p-values being the same as before all boils down to poor fitting of the model in the first place. 

Lastly - no matter what I tried, legends were not able to show up on the plots whatsoever. I tried different libraries for plotting too. Ultimately, I put a legend "description" in the figure header. 

# Conclusions

To conclude, we were able to successfully rank our genes, albeit with a few issues in the beginning. These ranks allowed us to support the results I was able to see specifically with the amount of upregulated genes I saw. Further studies showed clear support, especially with how Ritumaxab has an effect with up-regulation. 

# References
