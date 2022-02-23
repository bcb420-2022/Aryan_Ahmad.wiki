# Objective

Assignment 1 allowed us to choose an experiment dataset, and process it by cleaning, normalizing, and mapping the relevant parts. Here, I mainly wanted to talk about any issues I faced, which I outlined in the results portion.

# Procedure 

### Setup

For setup, we must make sure we have all packages downloaded. The packages used here were `BiocManager`, `biomaRt`, `edgeR`, `GEOmetadb`

### Finding a dataset

From lecture 3, the query 

```
"SELECT DISTINCT gse.title,gse.gse, gpl.title,",
             " gse.submission_date,",
             " gse.supplementary_file",
             "FROM",
             "  gse JOIN gse_gpl ON gse_gpl.gse=gse.gse",
             "  JOIN gpl ON gse_gpl.gpl=gpl.gpl",
             "WHERE",
             "  gse.submission_date > '2015-01-01' AND",
             "  gse.title LIKE '%Type 1 Diabetes%' AND", 
             "  gpl.organism LIKE '%Homo sapiens%'",
             "  ORDER BY gse.submission_date DESC",sep=" "
```

was performed upon the GEOmetadb SQLite database. From here, the experiment `GSE112594` was chosen.

### Loading

From here, the data was loaded in via `GEOquery` and put into a dataframe

### Cleaning

This raw data must be cleaned: so the following operations were done:

1. Get rid of duplicates
2. Filter low count genes

### Normalizing

We normalized via TMM, by plotting before as well as after to compare results. `DGEList` was heavily used and an MDS plot was plotted.

### Mapping

Mapping to HUGO was very straightforward. This dataset contained ENSEMBL nomenclature, so we simply made sure to replace them via the proper hgnc symbols via Merging

# Results

Overall this assignment was successful. There were no duplicates, which made cleaning very straightforward. However, there were issues within normalization and mapping. In normalization, there were several warnings under the pre-boxplot. Also, there was very slight change once we normalized, which may be an issue of improper variable usage when normalizing via TMM - this in turn also caused the MDS plot to not display whatsoever. When mapping, merging and replacing the datasets caused for my Mac to crash, saying that I ran out of application memory. Although I have an older laptop, this shouldn't be blamed on that. Perhaps the merging of the converted data as well as the regular data caused some memory leaks. I will make sure to look at both manually at first to see if there are any glaring problems

# Conclusions

Overall, I learned a lot and was successful. My next steps is to understand errors that were caused, and go to office hours so that I can understand why this bug was rising. 

# References

Isserlin, R. (2022). Lecture 4 - Data Exploration and Normalization. Retrieved from Quercus website: https://q.utoronto.ca/courses/248455/files/19273570?module_item_id=3476594

Isserlin, R. (2022). Lecture 5 - Data Exploration and ID Mapping. Retrieved from Quercus website: https://q.utoronto.ca/courses/248455/files/18120883?module_item_id=3463354

Linsley, P. S., Greenbaum, C. J., Rosasco, M., Presnell, S., Herold, K. C., & Dufort, M. J. (2019). Elevated T cell levels in peripheral blood predict poor clinical response following rituximab treatment in new-onset type 1 diabetes. Genes and Immunity, 20(4), 293–307. doi:10.1038/s41435-018-0032-1

Linsley PS, Greenbaum CJ, Rosasco MG, Presnell SR, Herold KC, Dufort MJ. (2018, May 12). Elevated T cell levels in peripheral blood predict poor clinical response following rituximab treatment in new-onset type 1 diabetes. Retrieved from Nih.gov website: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi