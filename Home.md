# Tutorial

In this tutorial, we will teach you how to successfully run our tool with a publicly available dataset. Please, read this tutorial carefully and if any problems arise, feel free to [create a new issue](https://github.com/mschecht/cellranger-snakemake/issues) in case your situation has not been addressed previously. If you have not installed our tool yet, please refer to the [installation instructions](https://github.com/mschecht/cellranger-snakemake?tab=readme-ov-file#installation-instructions) on the main page.

The tutorial is structured in three main sections: retrieving the test dataset, preparing the input files, and running the tool. Feel free to skip to any section of interest with the following table of contents: 

## Table of Contents

- [Tutorial](#tutorial)
  - [Table of Contents](#table-of-contents)
- [Set up your tutorial environment](#set-up-your-tutorial-environment)
    - [1. Download the test data](#1-download-the-test-data)
    - [2. Launch the conda environment](#2-launch-the-conda-environment)
- [GEX](#gex)
    - [1. Prepare GEX input files](#1-prepare-gex-input-files)
    - [2. Set GEX config file](#2-set-gex-config-file)
    - [3. GEX Config file parameters](#3-gex-config-file-parameters)
- [ATAC](#atac)
    - [1. Prepare ATAC input files](#1-prepare-atac-input-files)
    - [2. Set ATAC config file](#2-set-atac-config-file)
    - [3. ATAC Config file parameters](#3-atac-config-file-parameters)
- [ARC](#arc)
    - [1. Prepare ARC input files](#1-prepare-arc-input-files)
    - [2. Set ARC config file](#2-set-arc-config-file)
    - [3. ARC Config file parameters](#3-arc-config-file-parameters)
- [Running the workflow](#running-the-workflow)
    - [1. Run a dry run](#1-run-a-dry-run)
    - [2. make a dag file](#2-make-a-dag-file)
    - [3. Run the tool!](#3-run-the-tool)
    - [4. Launching on HPC](#4-launching-on-hpc)

***

# Set up your tutorial environment

### 1. Download the test data

For this tutorial, we are going to use a publicly available [Epi Multiome ATAC + Gene Expression](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-3-k-1-standard-2-0-0) dataset from 10x Genomics. This dataset is useful because it will work with the GEX, ATAC, or ARC sections of this tutorial. To get started follow the download instructions in this README here: `path/to/cellranger-snakemake/tests/README.md`

To start, please navigate to the test directory:

```bash
cd path/to/cellranger-snakemake/tests
```

### 2. Launch the conda environment

In case you have not already, you need to activate the conda environment of our tool in order to use it. The command line to do so is the following:

```bash
conda activate cellranger-snakemake
```

To make sure it is working as intended, run the following command line:

```bash
snakemake-run-cellranger --help 
```

In case the command line above does not work, please refer to the [installation instructions](https://github.com/mschecht/cellranger-snakemake?tab=readme-ov-file#installation-instructions) on the main page.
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
1 L1 pbmc_unsorted_3k 00_TEST_DATA/pbmc_unsorted_3k/gex_L1
1 L2 pbmc_unsorted_3k 00_TEST_DATA/pbmc_unsorted_3k/gex_L2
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

Lastly, the last parameters are related to output directory organization. Within ```directories:```, you may specify a custom name for ```LOGS_DIR```, ```CELLRANGERGEX_COUNT_DIR```, and ```CELLRANGERGEX_AGGR_DIR```. You may use the default directory names, or customize them as you seem fit by modifying only the values. Additionally, you may add a custom common suffix for all directories by adding a value to ```directories_suffix```. 

- `directories_suffix`:
- `directories`:


For this tutorial, this is how the final config file looks like, look can take a look at `GEX_default_config_filled_out.yaml`:

```yaml
reference: path/to/refdata-cellranger-arc-GRCh38-2024-A
libraries_GEX: libraries_list_GEX.tsv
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

| batch | capture | sample  | fastqs                   |
|-------|---------|---------|--------------------------|
| A     | 1       | ABC-A-1 | path/to/data/ATAC/fastqs/ |
| A     | 2       | IJK-A-2 | path/to/data/ATAC/fastqs/ |
| B     | 1       | XYZ-A-1 | path/to/data/ATAC/fastqs/ |

Column descriptions:
- `batch`: batch ID for grouping captures
- `capture`: capture identifier or lane on the 10X chip
- `sample`: prefix of the filenames of FASTQs to select
- `fastqs`: full path(s) to where the input FASTQ files are located - if providing multiple paths, separate them with commas.

For this section of the tutorial, we will use the file `libraries_list_ATAC.tsv`, which looks like this:

```shell
$ cat libraries_list_ATAC.tsv
batch capture sample fastqs
1 L3 pbmc_unsorted_3k path/to/cellranger-snakemake/tests/test_data/pbmc_unsorted_3k/atac_L3
1 L4 pbmc_unsorted_3k path/to/cellranger-snakemake/tests/test_data/pbmc_unsorted_3k/atac_L4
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

```yaml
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

Now that we have a default config file, it is necessary to update it with the data we have. Here are descriptions of each parameter:

**Necessary paths**:

These are paths to important files to start `cellranger-snakemake`:
- `reference`: path to the reference transcriptome for the data you are working with built with [cellranger-atac mkref](https://www.10xgenomics.com/support/cn/software/cell-ranger-atac/2.1/tutorials/inputs/creating-a-reference-package-mkref).
- `libraries_ATAC`: full path for the [`libraries_list_ATAC.tsv`](#1-Prepare-ATAC-input-files)

**HPC scheduler settings**:

The next two parameters, ```HPC_mode``` and ```mempercore```, are related to HPC scheduler settings. ```HPC_mode``` can be either "slurm", "pbs", "sge", or "" for local. Once ```HPC_mode``` is set, you may specify how many GB of RAM per CPU core using ```mempercore```. Note that if ```HPC_mode``` is empty (running locally), ```mempercore``` must also be empty. 

- `HPC_mode`: "slurm", "pbs", "sge", or "" for local
- `mempercore`: int or None

**[cellranger-atac count](https://www.10xgenomics.com/support/software/cell-ranger-atac/2.1/tutorials/running-pipelines/single-library-analysis-count) settings**

The `chemistry` parameter is used to specify the assay configuration for [cellranger-atac count](https://www.10xgenomics.com/support/software/cell-ranger-atac/2.1/tutorials/running-pipelines/single-library-analysis-count). By default the value is set to ```auto```, which is the recommended mode. Please refer to the official [10x Genomics website](https://www.10xgenomics.com/support/software/cell-ranger/latest/resources/cr-command-line-arguments) to learn which assay types are supported.

The next parameter, ```normalize```, is used to specify which normalization mode to be used during the [cellranger-atac aggr](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-aggr) step of our workflow. The values can be either "mapped" or "none". Please refer to the official [10x Genomics website](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-aggr#depth_normalization) to learn how normalization mode may affect your data.


- `chemistry`:
- `normalize`:

**Organizing output directories**

Lastly, the last parameters are related to output directory organization. Within ```directories:```, you may specify a custom name for ```LOGS_DIR```, ```CELLRANGERATAC_COUNT_DIR```, and ```CELLRANGERATAC_AGGR_DIR```. You may use the default directory names, or customize them as you seem fit by modifying only the values. Additionally, you may add a custom common suffix for all directories by adding a value to ```directories_suffix```. 

- `directories_suffix`:
- `directories`:



For this tutorial, this is how the final config file looks like:

```yaml
reference: ~/cellranger-snakemake/tests/refdata-cellranger-arc-GRCh38-2024-A
libraries_ATAC: ~/cellranger-snakemake/tests/libraries_list_ATAC.tsv
HPC_mode: 'slurm'
chemistry: ARC-v1
mempercore: 8
normalize: none
directories_suffix: none
directories:
  LOGS_DIR: 00_LOGS
  CELLRANGERATAC_COUNT_DIR: 01_CELLRANGERATAC_COUNT
  CELLRANGERATAC_AGGR_DIR: 02_CELLRANGERATAC_AGGR
```

**NOTICE** Here we changed the `chemistry` parameter to `ARC-v1` so that the ATAC tutorial can be compatible with single cell RNAseq data produced from the 10X dataset: [PBMC from a Healthy Donor - No Cell Sorting (3k)](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-3-k-1-standard-2-0-0). 

***

# ARC
### 1. Prepare ARC input files

For the ARC workflow, you will need to create a tab-separated file that contains the metadata and paths for your cellranger ARC [library csv files]() which contain paths to both GEX and ATAC fasta files. This file, which we will call `libraries_list_ARC.tsv` during this tutorial, follows the following format:

| batch | capture | CSV                                |
|-------|---------|------------------------------------|
| A     | 1       | path/to/data/ATAC/ARC_library.csv/ |
| A     | 2       | path/to/data/ATAC/ARC_library.csv/ |
| A     | 3       | path/to/data/ATAC/ARC_library.csv/ |

Column descriptions:
- `batch`: batch ID for grouping captures
- `capture`: capture identifier or lane on the 10X chip
- `CSV`: path to ARC library CSV (contains paths to fastas for both GEX and ATAC)

For this section of the tutorial, we will use the file `libraries_list_ARC.tsv`, which looks like this:

```shell
$ cat libraries_list_ARC.tsv
batch	capture	CSV
3	3A	00_TEST_DATA/pbmc_unsorted_3k_library.csv
```

### 2. Set ARC config file


### 3. ARC Config file parameters

***

# Running the workflow 
### 1. Run a dry run
### 2. make a dag file
### 3. Run the tool!
### 4. Launching on HPC
