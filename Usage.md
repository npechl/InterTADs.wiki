InterTADs consists of three major scripts (two of them perform the main functionalities and one for the visualization). 

In order to run the tool, the scripts should be executed with the following order:

1. ```Data_Integration.R```
2. ```TADiff.R```
3. ```Visualization.R```

### 1. Data Integration

For the Data Integration part, all datasets are separated into two folders, ```freq``` and ```counts``` (the user is able to define different folder names), based on the information they are carrying (frequency or score count values). Example of a frequency table can be found [here](https://github.com/nikopech/InterTADs/blob/master/Datasets/freq/sample_mutation_data.txt) and of a count table [here](https://github.com/nikopech/InterTADs/blob/master/Datasets/counts/sample_expr_data.txt).

The two folders are placed into a directory, along with a meta data file which provides information about the mapping between the columns for each dataset. For more details regarding the structure of this file please see [here](https://github.com/nikopech/InterTADs/blob/master/Datasets/meta-data.csv).

Moreover, the user can choose a folder name for the output table and a option about the Human Genome that is being used (accepted values are [`hg19`](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.13/) or [`hg38`](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.39)). 

The entire list of the inputs for the Data Integration is the following:

```
dir_name = "Datasets"

output_folder = "output_tables_test"

tech = "hg19" # or "hg38"

meta = "meta-data.csv"

counts_dir = "counts"

freq_dir = "freq"
```

where:

* `dir_name`: Directory of input datasets containing feature counts and frequency tables
* `output_folder`: Folder name for printing output tables
* `tech`: Human Genome Reference preferred
* `meta`: Meta data file name used
* `counts_dir`: Directory name of counts NGS data
* `freq_dir`: Directory name of freq NGS data

Once every input is provided, the script can be run by:

```
source("Data_Integration.R")
```

### 2. TADiff

For the TADiff part, the paths to the input and output folders must be provided. Also a [BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) file is needed containing information about the TADs. In order to run the script:

```
source("TADiff.R")
```

### 3. Visualization

For the visualization of the results, the paths to input and output data need to be provided:

```
source("Visualization.R")
```