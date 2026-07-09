# Perform Genomic Liftover

Abstract

An R/Bioconductor library to perform genomic liftover between different
genome assemblies with `GRanges` and `chain` file. Source Code:
<https://github.com/nahid18/easylift>

## Getting Started

### Installation

``` r

if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("easylift")
```

### Documentation

To view documentation:

``` r

browseVignettes("easylift")
```

### Import

``` r

library("easylift")
#> Loading required package: GenomicRanges
#> Loading required package: stats4
#> Loading required package: BiocGenerics
#> Loading required package: generics
#> 
#> Attaching package: 'generics'
#> The following objects are masked from 'package:base':
#> 
#>     as.difftime, as.factor, as.ordered, intersect, is.element, setdiff,
#>     setequal, union
#> 
#> Attaching package: 'BiocGenerics'
#> The following objects are masked from 'package:stats':
#> 
#>     IQR, mad, sd, var, xtabs
#> The following objects are masked from 'package:base':
#> 
#>     anyDuplicated, aperm, append, as.data.frame, basename, cbind,
#>     colnames, dirname, do.call, duplicated, eval, evalq, Filter, Find,
#>     get, grep, grepl, is.unsorted, lapply, Map, mapply, match, mget,
#>     order, paste, pmax, pmax.int, pmin, pmin.int, Position, rank,
#>     rbind, Reduce, rownames, sapply, saveRDS, table, tapply, unique,
#>     unsplit, which.max, which.min
#> Loading required package: S4Vectors
#> 
#> Attaching package: 'S4Vectors'
#> The following object is masked from 'package:utils':
#> 
#>     findMatches
#> The following objects are masked from 'package:base':
#> 
#>     expand.grid, I, unname
#> Loading required package: IRanges
#> Loading required package: Seqinfo
#> Loading required package: BiocFileCache
#> Loading required package: dbplyr
```

### Arguments

Create a `GRanges` object, assign a genome to it, and specify chain file

``` r

gr <- GRanges(
  seqname = Rle(
    c("chr1", "chr2"), 
    c(100000, 100000)
  ),
  ranges = IRanges(
    start = 1, end = 200000
  )
)
# Here, "hg19" is the source genome
genome(gr) <- "hg19"

# Here, we use the `system.file()` function because the chain file is in the
# package (however if you need to point to any other file on your machine,
# just do 'chain <- "path/to/your/hg19ToHg38.over.chain.gz"'):
chain <- system.file("extdata", "hg19ToHg38.over.chain.gz", package = "easylift")

gr
#> GRanges object with 200000 ranges and 0 metadata columns:
#>            seqnames    ranges strand
#>               <Rle> <IRanges>  <Rle>
#>        [1]     chr1  1-200000      *
#>        [2]     chr1  1-200000      *
#>        [3]     chr1  1-200000      *
#>        [4]     chr1  1-200000      *
#>        [5]     chr1  1-200000      *
#>        ...      ...       ...    ...
#>   [199996]     chr2  1-200000      *
#>   [199997]     chr2  1-200000      *
#>   [199998]     chr2  1-200000      *
#>   [199999]     chr2  1-200000      *
#>   [200000]     chr2  1-200000      *
#>   -------
#>   seqinfo: 2 sequences from hg19 genome; no seqlengths
```

### Run

Call `easylift` with `GRanges` object, target genome and the chain file.

``` r

# Here, "hg38" is the target genome
easylift(gr, "hg38", chain)
#> GRanges object with 300000 ranges and 0 metadata columns:
#>            seqnames        ranges strand
#>               <Rle>     <IRanges>  <Rle>
#>        [1]     chr1  10001-177376      *
#>        [2]    chr19 242824-242864      *
#>        [3]     chr1  10001-177376      *
#>        [4]    chr19 242824-242864      *
#>        [5]     chr1  10001-177376      *
#>        ...      ...           ...    ...
#>   [299996]     chr2  10001-200000      *
#>   [299997]     chr2  10001-200000      *
#>   [299998]     chr2  10001-200000      *
#>   [299999]     chr2  10001-200000      *
#>   [300000]     chr2  10001-200000      *
#>   -------
#>   seqinfo: 25 sequences (1 circular) from hg38 genome
```

### Run with BiocFileCache

To use `BiocFileCache` for the chain file, add it to the cache:

``` r

chain_file <- "/path/to/your/hg19ToHg38.over.chain.gz"
bfc <- BiocFileCache()

# Add chain file to cache if already not available
if (nrow(bfcquery(bfc, basename(chain_file))) == 0)
    bfcadd(bfc, chain_file)
```

Then, use it in `easylift`:

``` r

easylift(gr, "hg38") 
# or
gr |> easylift("hg38")
```

## Citation

To cite package `easylift` in publications use:

Al Nahid A, Pagès H, Love M (2023). *easylift: An R package to perform
genomic liftover*. R package version 1.0.0,
<https://github.com/nahid18/easylift>.

A BibTeX entry for LaTeX users is

      @Manual{,
        title = {easylift: An R package to perform genomic liftover},
        author = {Abdullah Al Nahid, Hervé Pagès, Michael Love},
        year = {2023},
        note = {R package version 1.0.0},
        url = {https://github.com/nahid18/easylift},
      }

Please note that the `easylift` was only made possible thanks to many
other R and bioinformatics software authors, which are cited either in
the vignettes and/or the paper(s) describing this package.

## Code of Conduct

Please note that the `easylift` project is released with a [Contributor
Code of Conduct](http://bioconductor.org/about/code-of-conduct/). By
contributing to this project, you agree to abide by its terms.

## Session information

``` r

sessionInfo()
#> R version 4.6.1 (2026-06-24)
#> Platform: x86_64-pc-linux-gnu
#> Running under: Ubuntu 24.04.4 LTS
#> 
#> Matrix products: default
#> BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
#> LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.26.so;  LAPACK version 3.12.0
#> 
#> locale:
#>  [1] LC_CTYPE=C.UTF-8       LC_NUMERIC=C           LC_TIME=C.UTF-8       
#>  [4] LC_COLLATE=C.UTF-8     LC_MONETARY=C.UTF-8    LC_MESSAGES=C.UTF-8   
#>  [7] LC_PAPER=C.UTF-8       LC_NAME=C              LC_ADDRESS=C          
#> [10] LC_TELEPHONE=C         LC_MEASUREMENT=C.UTF-8 LC_IDENTIFICATION=C   
#> 
#> time zone: UTC
#> tzcode source: system (glibc)
#> 
#> attached base packages:
#> [1] stats4    stats     graphics  grDevices utils     datasets  methods  
#> [8] base     
#> 
#> other attached packages:
#>  [1] easylift_1.11.0      BiocFileCache_3.2.0  dbplyr_2.6.0        
#>  [4] GenomicRanges_1.64.0 Seqinfo_1.2.0        IRanges_2.46.0      
#>  [7] S4Vectors_0.50.1     BiocGenerics_0.58.1  generics_0.1.4      
#> [10] BiocStyle_2.40.0    
#> 
#> loaded via a namespace (and not attached):
#>  [1] SummarizedExperiment_1.42.0 rjson_0.2.23               
#>  [3] xfun_0.59                   bslib_0.11.0               
#>  [5] httr2_1.2.3                 lattice_0.22-9             
#>  [7] Biobase_2.72.0              vctrs_0.7.3                
#>  [9] tools_4.6.1                 bitops_1.0-9               
#> [11] parallel_4.6.1              curl_7.1.0                 
#> [13] tibble_3.3.1                RSQLite_3.53.3             
#> [15] blob_1.3.0                  pkgconfig_2.0.3            
#> [17] R.oo_1.27.1                 Matrix_1.7-5               
#> [19] cigarillo_1.2.0             desc_1.4.3                 
#> [21] lifecycle_1.0.5             compiler_4.6.1             
#> [23] Rsamtools_2.28.0            textshaping_1.0.5          
#> [25] Biostrings_2.80.1           codetools_0.2-20           
#> [27] GenomeInfoDb_1.48.0         htmltools_0.5.9            
#> [29] sass_0.4.10                 RCurl_1.98-1.19            
#> [31] yaml_2.3.12                 crayon_1.5.3               
#> [33] pillar_1.11.1               pkgdown_2.2.1              
#> [35] jquerylib_0.1.4             R.utils_2.13.0             
#> [37] BiocParallel_1.46.0         DelayedArray_0.38.2        
#> [39] cachem_1.1.0                abind_1.4-8                
#> [41] tidyselect_1.2.1            digest_0.6.39              
#> [43] dplyr_1.2.1                 restfulr_0.0.17            
#> [45] bookdown_0.47               grid_4.6.1                 
#> [47] fastmap_1.2.0               SparseArray_1.12.2         
#> [49] cli_3.6.6                   magrittr_2.0.5             
#> [51] S4Arrays_1.12.0             XML_3.99-0.23              
#> [53] filelock_1.0.3              UCSC.utils_1.8.0           
#> [55] rappdirs_0.3.4              bit64_4.8.2                
#> [57] rmarkdown_2.31              XVector_0.52.0             
#> [59] httr_1.4.8                  matrixStats_1.5.0          
#> [61] bit_4.6.0                   otel_0.2.0                 
#> [63] ragg_1.5.2                  R.methodsS3_1.8.2          
#> [65] memoise_2.0.1               evaluate_1.0.5             
#> [67] knitr_1.51                  BiocIO_1.22.0              
#> [69] rtracklayer_1.72.0          rlang_1.3.0                
#> [71] glue_1.8.1                  DBI_1.3.0                  
#> [73] BiocManager_1.30.27         jsonlite_2.0.0             
#> [75] R6_2.6.1                    MatrixGenerics_1.24.0      
#> [77] GenomicAlignments_1.48.0    systemfonts_1.3.2          
#> [79] fs_2.1.0
```
