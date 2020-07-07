## Installation

You can simply clone the repository by using [git](https://git-scm.com/):

```
git clone https://github.com/nikopech/InterTADs
```

Before running any scripts, make sure the following packages are installed in your machine:
```
install.packages(c("data.table", "tidyverse", "gplots", "png", "gghalves"))
devtools::install_github("stephenturner/annotables")
```
...and from [Bioconductor](https://www.bioconductor.org/):
```
BiocManager::install(c("TxDb.Hsapiens.UCSC.hg19.knownGene", "TxDb.Hsapiens.UCSC.hg38.knownGene", "GenomicRanges", "org.Hs.eg.db", "systemPipeR", "karyoploteR"))
```