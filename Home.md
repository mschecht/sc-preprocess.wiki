# Tutorial

In this tutorial, we will teach you how to successfully run our tool with a publicly available dataset. Please, read this tutorial carefully and if any problems arise, feel free to [create a new issue](https://github.com/mschecht/cellranger-snakemake/issues) in case your situation hasn't been addressed previously.

The tutorial is structured in three main sections: retrieving the test dataset, preparing the input files, and running the tool. Feel free to skip to any section of interest with the following table of contents: 

## Table of Contents

* [Set up your tutorial environment](#Set-up-your-tutorial-environment)
  * [1. Download the data](#1-Download-the-data)
  * [2. Organize the directory structure](#2-Organize-the-directory-structure)
  * [3. Verify the download](#3-Verify-the-download)
  * [4. Launch the conda environment](#4-Launch-the-conda-environment)
* [GEX](#GEX)
  * [1. Prepare input files](#1-Prepare-GEX-input-files)
  * [2. Set config file](#2-Set-GEX-config-file)
  * [3. Config file parameters](#3-GEX-Config-file-parameters)
* [ATAC](#ATAC)
  * [1. Prepare input files](#1-Prepare-ATAC-input-files)
  * [2. Set config file](#2-Set-ATAC-config-file)
  * [3. Config file parameters](#3-ATAC-Config-file-parameters)
* [ARC](#ARC)
  * [1. Prepare input files](#1-Prepare-ARC-input-files)
  * [2. Set config file](#2-Set-ARC-config-file)
  * [3. Config file parameters](#3-ARC-Config-file-parameters)
* [Running the workflow](#Running-the-workflow)
  * [1. Run a dry run](#1-Run-a-dry-run)
  * [2. Make a dag file](#2-Make-a-dag-file)
  * [3. Run the tool!](#3-Run-the-tool!)
  * [4. Launching on HPC](#3-Launching-on-HPC)

***

# Set up your tutorial environment
### 1. Download the data
For our tutorial, we are gonna use the reference transcriptome publicly available at the 10x Genomics website which can be found [here](https://www.10xgenomics.com/support/software/cell-ranger/downloads). If you would like to use it as well, download it by using the following command and unzip it.

```bash
wget "https://cf.10xgenomics.com/supp/cell-exp/refdata-gex-GRCh38-2024-A.tar.gz"
```

### 2. Organize the directory structure
### 3. Verify the download
### 4. Launch the conda environment

***

You may skip to the data modality of your interest: [GEX](#GEX), [ATAC](#ATAC), [ARC](#ARC).

# GEX
### 1. Prepare GEX input files 

For the GEX workflow, you will need to create a tab-separated file that contains the metadata and paths for your cellranger libraries. This file, which we will call `libraries_list_GEX.tsv` during this tutorial, follows the following format:

| batch | capture | sample  | fastqs                   |
|-------|---------|---------|--------------------------|
| A     | 1       | ABC-A-1 | path/to/data/GEX/fastqs/ |
| A     | 2       | IJK-A-2 | path/to/data/GEX/fastqs/ |
| B     | 1       | XYZ-A-1 | path/to/data/GEX/fastqs/ |

Column descriptions:
- `batch`: batch ID for grouping captures
- `capture`: capture identifier or lane on the 10X chip
- `sample`: prefix of the filenames of FASTQs to select
- `fastqs`: full path(s) to where the input FASTQ files are located - if providing multiple paths, separate them with commas.

For this section of the tutorial, we will use the file `libraries_list_GEX.tsv`, which looks like this:

```shell
$ cat libraries_list_GEX.tsv
batch capture sample fastqs
1 L1 pbmc_unsorted_3k path/to/cellranger-snakemake/tests/test_data/pbmc_unsorted_3k/gex_L1
1 L2 pbmc_unsorted_3k path/to/cellranger-snakemake/tests/test_data/pbmc_unsorted_3k/gex_L2
```

### 2. Set GEX config file

For the config file necessary for this workflow, you will first need to generate it. To do so, run the following command line:

```bash
snakemake-run-cellranger --workflow GEX --get-default-config
```

By default, our tool will create a config file named `GEX_default_config.yaml` but if you want to personalize it, just add a name after the `--get-default-config` flag, like so:

```bash
snakemake-run-cellranger --workflow GEX --get-default-config GEX_config.yaml
```

Once generated, your config file by default will look like this:

```yaml
reference: /path/to/cellranger-reference
libraries_GEX: /path/to/libraries_list_GEX.tsv
HPC_mode: ''
chemistry: auto
mempercore: ''
normalize: none
directories_suffix: none
directories:
  LOGS_DIR: 00_LOGS
  CELLRANGERGEX_COUNT_DIR: 01_CELLRANGERGEX_COUNT
  CELLRANGERGEX_AGGR_DIR: 02_CELLRANGERGEX_AGGR
```

### 3. GEX Config file parameters

Now that we have a default config file, it is necessary to update it with the data we have. Here are descriptions of each parameter:

**Necessary paths**:

These are paths to important files to start `cellranger-snakemake`:
- `reference`: path to the reference transcriptome for the data you are working with built with [cellranger mkref](https://www.10xgenomics.com/support/software/cell-ranger/latest/tutorials/cr-tutorial-mr).
- `libraries_GEX`: full path for the [`libraries_list_GEX.tsv`](#1-Prepare-GEX-input-files)

**HPC scheduler settings**:

The next two parameters, ```HPC_mode``` and ```mempercore```, are related to HPC scheduler settings. ```HPC_mode``` can be either "slurm", "pbs", "sge", or "" for local. Once ```HPC_mode``` is set, you may specify how many GB of RAM per CPU core using ```mempercore```. Note that if ```HPC_mode``` is empty (running locally), ```mempercore``` must also be empty. 

- `HPC_mode`: "slurm", "pbs", "sge", or "" for local
- `mempercore`: int or None

**[cellranger count](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-gex-count) settings**

The `chemistry` parameter is used to specify the assay configuration for [cellranger count](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-gex-count). By default the value is set to ```auto```, which is the recommended mode. Please refer to the official [10x Genomics website](https://www.10xgenomics.com/support/software/cell-ranger/latest/resources/cr-command-line-arguments) to learn which assay types are supported.

The next parameter, ```normalize```, is used to specify which normalization mode to be used during the [cellranger aggr](https://www.10xgenomics.com/support/software/cell-ranger/8.0/tutorials/outputs/cr-outputs-aggr-outputs) step of our workflow. The values can be either "mapped" or "none". Please refer to the official [10x Genomics website](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-aggr#depth_normalization) to learn how normalization mode may affect your data.


- `chemistry`:
- `normalize`:

**Organizing output directories**

Lastly, the last parameters are related to output directory organization. Within ```directories:```, you may specify a custom name for ```LOGS_DIR```, ```CELLRANGERGEX_COUNT_DIR```, and ```CELLRANGERGEX_AGGR_DIR```. You may use the default directory names, or customize them as you seem fit by modifying only the values. Additionally, you may add a custom common prefix for all directories by adding a value to ```directories_prefix```. 

- `directories_suffix`:
- `directories`:



For this tutorial, this is how the final config file looks like:

```yaml
reference: ~/cellranger-snakemake/tests/refdata-cellranger-arc-GRCh38-2024-A
libraries_GEX: ~/cellranger-snakemake/tests/libraries_list_GEX.tsv
HPC_mode: 'slurm'
chemistry: ARC-v1
mempercore: 8
normalize: none
directories_suffix: none
directories:
  LOGS_DIR: 00_LOGS
  CELLRANGERGEX_COUNT_DIR: 01_CELLRANGERGEX_COUNT
  CELLRANGERGEX_AGGR_DIR: 02_CELLRANGERGEX_AGGR
```

**NOTICE** Here we changed the `chemistry` parameter to `ARC-v1` so that the GEX tutorial can be compatible with single cell RNAseq data produced from the 10X dataset: [PBMC from a Healthy Donor - No Cell Sorting (3k)](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-3-k-1-standard-2-0-0). 

***

# ATAC
### 1. Prepare ATAC input files

For the ATAC workflow, you will need to create a tab-separated file that contains the metadata and paths for your cellranger libraries. This file, which we will call `libraries_list_ATAC.tsv` during this tutorial, follows the following format:

```
batch capture sample fastqs
B 1 ABC-B-1 /data/ATAC/fastqs/
```

In which `batch` is the batch ID for grouping captures, with no underscores allowed; `capture` is the capture identifier, with no underscores allowed as well; `sample` is the prefix of the filenames of FASTQs to select; and `fastqs` contains the full path(s) to the where the input FASTQ files are located - if providing multiple paths, separate them with commas. 

As such, with our example dataset, the `libraries_list_ATAC.tsv` will look like this:

```
batch capture sample fastqs
1 L1 pbmc_unsorted_3k ~/cellranger-snakemake/tests/test_data/pbmc_unsorted_3k/atac_L1
1 L2 pbmc_unsorted_3k ~/cellranger-snakemake/tests/test_data/pbmc_unsorted_3k/atac_L2
```

### 2. Set ATAC config file

For the config file necessary for this workflow, you will first need to generate it. To do so, run the following command line:

```
snakemake-run-cellranger --workflow ATAC --get-default-config
```

By default, our tool will create a config file named `ATAC_default_config.yaml` but if you want to personalize it, just add a name after the `--get-default-config` flag, like so:

```
snakemake-run-cellranger --workflow ATAC --get-default-config ATAC_config.yaml
```

Once generated, your config file by default will look like this:

```
reference: /path/to/cellranger-reference
libraries_ATAC: /path/to/libraries_list_ATAC.tsv
HPC_mode: ''
chemistry: auto
mempercore: ''
normalize: none
directories_suffix: none
directories:
  LOGS_DIR: 00_LOGS
  CELLRANGERATAC_COUNT_DIR: 01_CELLRANGERATAC_COUNT
  CELLRANGERATAC_AGGR_DIR: 02_CELLRANGERATAC_AGGR
```

### 3. ATAC Config file parameters

Now that we have a default config file, it is necessary to update it with the data we have.

The first parameter, `reference`, is the path to the reference for the data you are working with built with [cellranger-atac mkref](https://www.10xgenomics.com/support/cn/software/cell-ranger-atac/2.1/tutorials/inputs/creating-a-reference-package-mkref). For our tutorial, we are gonna use the reference transcriptome publicly available at the 10x Genomics website which can be found [here](https://www.10xgenomics.com/support/software/cell-ranger/downloads). If you would like to use it as well, download it by using the following command and unzip it.

```
wget "https://cf.10xgenomics.com/supp/cell-exp/refdata-gex-GRCh38-2024-A.tar.gz"
```

The second parameter, ```libraries_ ATAC```, is the full path for the tab-separated library file generated [earlier](#1-Prepare-ATAC-input-files) in this tutorial. In our case, it is ```libraries_list_ATAC.tsv```. 

The next two parameters, ```HPC_mode``` and ```mempercore```, are related to HPC scheduler settings. ```HPC_mode``` can be either "slurm", "pbs", "sge", or "" for local. Once ```HPC_mode``` is set, you may specify how many GB of RAM per CPU core using ```mempercore```. Note that if ```HPC_mode``` is empty (running locally), ```mempercore``` must also be empty. 

The next parameter, ```chemistry```, is used to specify the assay configuration for [cellranger-atac count](https://www.10xgenomics.com/support/software/cell-ranger-atac/2.1/tutorials/running-pipelines/single-library-analysis-count). By default the value is set to ```auto```, which is the recommended mode. Please refer to the official [10x Genomics website](https://www.10xgenomics.com/support/software/cell-ranger/latest/resources/cr-command-line-arguments) to learn which assay types are supported.

The next parameter, ```normalize```, is used to specify which normalization mode to be used during the [cellranger-atac aggr](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-aggr) step of our workflow. The values can be either "mapped" or "none". Please refer to the official [10x Genomics website](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-aggr#depth_normalization) to learn how normalization mode may affect your data.

Lastly, the last parameters are related to output directory organization. Within ```directories:```, you may specify a custom name for ```LOGS_DIR```, ```CELLRANGERATAC_COUNT_DIR```, and ```CELLRANGERATAC_AGGR_DIR```. You may use the default directory names, or customize them as you seem fit by modifying only the values. Additionally, you may add a custom common prefix for all directories by adding a value to ```directories_prefix```. 

For this tutorial, this is how the final config file looks like:

```
reference: ~/cellranger-snakemake/tests/refdata-cellranger-arc-GRCh38-2024-A
libraries_ATAC: ~/cellranger-snakemake/tests/libraries_list_ATAC.tsv
HPC_mode: 'slurm'
chemistry: auto
mempercore: 8
normalize: none
directories_suffix: none
directories:
  LOGS_DIR: 00_LOGS
  CELLRANGERATAC_COUNT_DIR: 01_CELLRANGERATAC_COUNT
  CELLRANGERATAC_AGGR_DIR: 02_CELLRANGERATAC_AGGR
```

***

# ARC
### 1. Prepare ARC input files
### 2. Set ARC config file
### 3. ARC Config file parameters

***

# Running the workflow 
### 1. Run a dry run
### 2. make a dag file
### 3. Run the tool!
### 4. Launching on HPC
