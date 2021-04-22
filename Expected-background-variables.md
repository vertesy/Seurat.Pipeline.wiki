Seurat.Pipeline uses some "background" variables that are expected to be defined in the global environment. These are
- [x] `p` storing all parameters
- [x] `meta.tags` storing the categorical descriptors for each cell in an integrated dataset (i.e. what cell line, original dataset, protocol)
- [x] `n.datasets` storing the number of datasets that were integrated
- [x] `all.genes` storing the name of all genes >>> helps you to find each gene by `all.genes$starttypinng_and_hit_tab`. This is just convenience, not required.

### Backup variables to Seurat object

```r
  # Save meta.data ------------------------
  combined.obj <- calc.q90.Expression.and.set.all.genes(obj = combined.obj)  # Sets combined.obj@misc$'all.genes' and 'all.genes' variables.
  combined.obj@misc$'n.datasets'  <- n.datasets
  combined.obj@misc$'meta.tags'   <- meta.tags
  combined.obj@misc$'p'           <- p

```




### Recall variables from Seurat object

```r
  recall.parameters()
  recall.all.genes()
  recall.meta.tags.n.datasets()
```


