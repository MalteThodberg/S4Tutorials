
<!-- README.md is generated from README.Rmd. Please edit that file -->

# S4Tutorials

<!-- badges: start -->
<!-- badges: end -->

S4Tutorials is a collection of copy-pastable tutorials on extending S4
classes in R/Bioconductor. Each tutorial is saved as a vignette in the
package.

## Installation

You can install the development version of S4Tutorials from
[GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("MalteThodberg/S4Tutorials", dependencies=TRUE)
```

## Notes and TO-DO

The following topics would be interesting to add:

- Adding package roxygen2 docs to a package using S4: Where to document
  classes, generics, methods, etc.
- The role of virtual classes in Bioconductor: Explanation of why we
  have GRanges and GenomicRanges, DFrame and DataFrame, etc., see
  <https://bioconductor.org/help/course-materials/2019/BiocDevelForum/02-DataFrame.pdf>
- How to avoid making new classes and generics: Using mcols/metadata and
  checks instead, reusing from BiocGenerics and similar, using coercions
  instead of dispatch, etc.
- Adding links to already existing documentations in Bioconductor:
  SummarizedExperiment, SingleCellExperiment, DelayedArray, etc.
