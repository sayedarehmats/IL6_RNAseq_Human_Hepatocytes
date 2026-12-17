# RNA-seq Analysis of IL-6-Treated Human Primary Hepatocytes

## Project Overview

This project investigates gene-expression changes in human primary hepatocytes following 6 hours of interleukin-6 (IL-6) treatment.

The aim was to identify differentially expressed genes between IL-6-treated and untreated cells and explore the biological functions and pathways associated with the observed changes.

This project was completed as a practical bioinformatics learning and portfolio project using publicly available RNA-seq data.

## Research Question

What gene-expression changes are associated with 6 hours of IL-6 treatment in human primary hepatocytes?

## Dataset

- **GEO accession:** GSE202045
- **Organism:** Homo sapiens
- **Biological material:** Human primary hepatocytes
- **Treatment:** IL-6
- **Time point:** 6 hours
- **Comparison:** IL-6-treated versus untreated control
- **Samples:** 6 biological samples
- **Replicates:** 3 per condition

The six samples were divided into:

- Control: IL-6-negative (3 samples)
- Treatment: IL-6-positive (3 samples)

Dataset source: [NCBI GEO – GSE202045](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE202045)

## Analysis Workflow

The project involved the following steps:
1. Count-matrix preparation and validation
2. Differential gene-expression analysis using DESeq2
3. Functional enrichment analysis using g:Profiler
4. Candidate gene inspection
5. Data visualization, including a volcano plot, heatmap and PCA

## Important Data-Processing Note

The six-sample differential-expression analysis was performed using the count matrix supplied by the original study.

## Main Results

Using DESeq2 with an adjusted p-value threshold of 0.05:

- 411 genes were identified as significantly differentially expressed.
- 264 genes were upregulated in the IL-6-treated group.
- 147 genes were downregulated in the IL-6-treated group.

Some notable upregulated genes included:

- **HAMP**
- **SOCS1**
- **CRP**
- **CISH**

Some notable downregulated genes included:

- **NR0B2**
- **ABCG5**
- **ABCG8**
- **DGAT2**
- **ACSM2A**

Functional enrichment analysis showed that upregulated genes were associated with cytokine-related and JAK-STAT signalling terms. Downregulated genes showed enrichment of terms related to lipid, cholesterol and sterol homeostasis.

These enrichment results describe associations among the selected genes; they do not independently prove pathway activation or inhibition.

## Visualizations

The analysis includes:

- Volcano plot of differentially expressed genes
- Heatmap of selected differentially expressed genes
- PCA plot of sample-level expression patterns

The PCA did not show clear separation between the two treatment groups. This observation was considered when interpreting the results.

## Tools and Technologies

- Python
- R
- Bioconductor
- DESeq2
- g:Profiler
- Google Colab
- Git and GitHub


```
```


## Limitations

- The six-sample analysis included three biological replicates per condition.
- The supplied count matrix was used for the six-sample differential-expression analysis.
- PCA did not show clear separation between the treatment groups.
- Functional enrichment results indicate associations and do not establish direct pathway activation or inhibition.
- RNA expression changes do not necessarily represent changes in protein abundance or biological activity.
- No new laboratory experiments or independent experimental validation were performed.

## Conclusion

This project provided practical experience in RNA-seq data analysis,  differential gene-expression analysis, functional enrichment and visualization.

The results identified gene-expression changes associated with IL-6 treatment in human primary hepatocytes, including cytokine-related and metabolic gene-expression patterns.

The project helped develop practical skills in RNA-seq processing, R, Python, Linux and interpretation of transcriptomic results.
