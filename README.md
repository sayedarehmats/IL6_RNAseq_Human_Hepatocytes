# RNA-seq analysis of IL-6-treated human hepatocytes

## Question
Which genes and pathways change in human primary hepatocytes after
6 hours of IL-6?

## Data
- GEO: GSE202045 (raw gene counts)
- 3 control and 3 IL-6 samples, 6 hours
- Study: Lukowski et al., 2015, Genomics
  (https://doi.org/10.1016/j.ygeno.2015.05.001)

## Steps
1. Load raw counts
2. Quality check
3. Remove very low genes
4. PCA and sample correlation
5. DESeq2 (design: ~ replicate + condition)
6. Model checks
7. Volcano plot and heatmap
8. Pathway analysis (g:Profiler)
9. Key genes

## Main results
- 2,227 significant genes (padj < 0.05): 1,137 up, 1,090 down
- Up: inflammatory response, cytokine and interleukin signaling,
  ribosome biogenesis
- Down: fatty acid, small molecule and xenobiotic metabolism

![Volcano plot](results/5_volcano.png)
![Heatmap](results/6_heatmap.png)

## Files
- `IL6_RNAseq.ipynb`: full analysis
- `results/`: tables and figures

## How to run
Open the notebook in Google Colab and choose Runtime > Run all.

## Notes
- `p_value` in the pathway files is already corrected for multiple testing.
- Key genes were selected by hand from known IL-6 biology.

## Limitations
- 3 replicates per group and one time point
- Replicate pairing is inferred from the data; GEO does not state it
- No laboratory validation

## Tools
Python (pandas, matplotlib, seaborn), R (DESeq2 1.50.2), g:Profiler
