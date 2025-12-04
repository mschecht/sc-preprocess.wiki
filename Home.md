# Tutorial and development test dataset

In this wiki, we will teach you how to successfully run `snakemake-run-cellranger` with a publicly available single-cell dataset from 10X genomics. Additionally, this tutorial acts as a test dataset for any developers who want to contribute to the project. Please, read this tutorial carefully and if any problems arise, [create a new issue](https://github.com/mschecht/cellranger-snakemake/issues) so we can improve it for all users. If you have not installed our tool yet, please refer to the [installation instructions](https://github.com/mschecht/cellranger-snakemake?tab=readme-ov-file#installation-instructions) on the main page.

The tutorial is structured in three main sections: downloading the test dataset, preparing the input files, and running the tool. Feel free to skip to any section of interest with the following table of contents: 

## Table of Contents

- [Tutorial and development test dataset](#tutorial-and-development-test-dataset)
  - [Table of Contents](#table-of-contents)
- [Set up your tutorial and development environment](#set-up-your-tutorial-and-development-environment)
    - [1. Download PBMC 3k Dataset](#1-download-pbmc-3k-dataset)
    - [2. Verify initial download dataset Structure](#2-verify-initial-download-dataset-structure)
    - [3. Re-organize the directory structure for GEX/ATAC and ARC testing](#3-re-organize-the-directory-structure-for-gexatac-and-arc-testing)
    - [2. Launch the conda environment](#2-launch-the-conda-environment)
- [Setting up your environment for GEX, ATAC, and ARC workflow](#setting-up-your-environment-for-gex-atac-and-arc-workflow)
    - [1. Prepare GEX input files](#1-prepare-gex-input-files)
      - [Prepare ARC input files](#prepare-arc-input-files)
    - [2. Setup config files](#2-setup-config-files)
    - [3. Understanding GEX Config File Parameters](#3-understanding-gex-config-file-parameters)
      - [Required Paths](#required-paths)
      - [Rule resources settings](#rule-resources-settings)
      - [HPC Scheduler Settings](#hpc-scheduler-settings)
      - [Cell Ranger Count Settings](#cell-ranger-count-settings)
      - [Output Directory Organization](#output-directory-organization)
    - [4. Using the Tutorial Config File](#4-using-the-tutorial-config-file)
      - [Edit the Config File for Your System](#edit-the-config-file-for-your-system)
      - [Verify Your Config File](#verify-your-config-file)
      - [Optional: Adjust for Your HPC Environment](#optional-adjust-for-your-hpc-environment)
- [Running GEX or ATAC](#running-gex-or-atac)
    - [1. Run a dry run](#1-run-a-dry-run)
    - [2. make a dag file](#2-make-a-dag-file)
    - [3. Run the tool!](#3-run-the-tool)
    - [4. Launching on HPC](#4-launching-on-hpc)
- [Running ARC](#running-arc)
    - [1. Run a dry run](#1-run-a-dry-run-1)
    - [2. make a dag file](#2-make-a-dag-file-1)
    - [3. Run the tool!](#3-run-the-tool-1)
    - [4. Launching on HPC](#4-launching-on-hpc-1)
- [Debugging](#debugging)
  - [Unlocking a directory](#unlocking-a-directory)

***

# Set up your tutorial and development environment

This wiki tutorial will setup a test dataset for `cellranger-snakemake` for both new users as well as developers who need test cases for each of the workflow modes.  Follow the steps below to download, set up the required test datasets, and run basic commands. 

### 1. Download PBMC 3k Dataset

For this tutorial, we are going to use a publicly available [Epi Multiome ATAC + Gene Expression](https://www.10xgenomics.com/products/epi-multiome) 10x Genomics dataset called [PBMC 3k (no cell sorting)](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-3-k-1-standard-2-0-0) - a multiome dataset that contains gene expression (GEX) and ATAC modalities. Furthermore, we are also going to utilize a shared [public reference](https://www.10xgenomics.com/support/software/cell-ranger-arc/downloads) from 10x Genomics that works for both GEX, ATAC, and ARC. 

To start, please navigate to the directory `cellranger-snakemake/tests/`. You can add in the path to where you cloned the repo here:

```bash
CELLRANGER_PATH=""
cd "${CELLRANGER_PATH}"/tests
```

Now we will download the test dataset and the reference:

```bash
# Create directory for downloaded files
mkdir -p 00_TEST_DATA/
cd 00_TEST_DATA/

# Download FASTQ files (tar archive)
wget https://s3-us-west-2.amazonaws.com/10x.files/samples/cell-arc/2.0.0/pbmc_unsorted_3k/pbmc_unsorted_3k_fastqs.tar

# Download library CSV file
wget https://cf.10xgenomics.com/samples/cell-arc/2.0.0/pbmc_unsorted_3k/pbmc_unsorted_3k_library.csv

# Download reference (tar.gz archive)
wget https://cf.10xgenomics.com/supp/cell-arc/refdata-cellranger-arc-GRCh38-2024-A.tar.gz

# Extract the FASTQ files and reference
tar -xf pbmc_unsorted_3k_fastqs.tar
tar -xzf refdata-cellranger-arc-GRCh38-2024-A.tar.gz

# Clean up
rm pbmc_unsorted_3k_fastqs.tar
rm refdata-cellranger-arc-GRCh38-2024-A.tar.gz

cd ..
```

### 2. Verify initial download dataset Structure

After extraction, your `00_TEST_DATA/` directory should contain the following:

```bash
$ tree 00_TEST_DATA/pbmc_unsorted_3k/
00_TEST_DATA/pbmc_unsorted_3k/
├── atac/
│   ├── pbmc_unsorted_3k_S3_L001_I1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L001_R1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L001_R2_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L001_R3_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L002_I1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L002_R1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L002_R2_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L002_R3_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L003_I1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L003_R1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L003_R2_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L003_R3_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L004_I1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L004_R1_001.fastq.gz
│   ├── pbmc_unsorted_3k_S3_L004_R2_001.fastq.gz
│   └── pbmc_unsorted_3k_S3_L004_R3_001.fastq.gz
└── gex/
    ├── pbmc_unsorted_3k_S01_L003_I1_001.fastq.gz
    ├── pbmc_unsorted_3k_S01_L003_I2_001.fastq.gz
    ├── pbmc_unsorted_3k_S01_L003_R1_001.fastq.gz
    ├── pbmc_unsorted_3k_S01_L003_R2_001.fastq.gz
    ├── pbmc_unsorted_3k_S01_L004_I1_001.fastq.gz
    ├── pbmc_unsorted_3k_S01_L004_I2_001.fastq.gz
    ├── pbmc_unsorted_3k_S01_L004_R1_001.fastq.gz
    └── pbmc_unsorted_3k_S01_L004_R2_001.fastq.gz
```

### 3. Re-organize the directory structure for GEX/ATAC and ARC testing

Here we will subset and rearrange the 10x multiome ARC dataset ([PBMC 3k (no cell sorting)](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-3-k-1-standard-2-0-0)) into separate GEX and ATAC test datasets: 

```bash
cd "${CELLRANGER_PATH}"/tests/00_TEST_DATA/pbmc_unsorted_3k/

# Subset ATAC test data
mkdir atac_L3
mkdir atac_L4
cp atac/pbmc_unsorted_3k_S3_L003_* atac_L3/
cp atac/pbmc_unsorted_3k_S3_L004_* atac_L4/

# Subset GEX data
mkdir gex_L3
mkdir gex_L4
cp gex/pbmc_unsorted_3k_S01_L003_* gex_L3/
cp gex/pbmc_unsorted_3k_S01_L004_* gex_L4/

cd - 
```

Also, edit `pbmc_unsorted_3k_library.csv` and add absolute paths to the fastqs column

```bash
$ cat tests/00_TEST_DATA/pbmc_unsorted_3k_library.csv
fastqs,sample,library_type
/path/to/fastqs/pbmc_unsorted_3k/gex,pbmc_unsorted_3k,Gene Expression
/path/to/fastqs/pbmc_unsorted_3k/atac,pbmc_unsorted_3k,Chromatin Accessibility
```

### 2. Launch the conda environment

In case you have not already, please activate the `cellranger-snakemake` conda environment with the following command:

```bash
conda activate cellranger-snakemake
```

To make sure it is working as intended, run the following command line:

```bash
snakemake-run-cellranger --help 
```

In case the command line above does not work, please refer to the [installation instructions](https://github.com/mschecht/cellranger-snakemake?tab=readme-ov-file#installation-instructions) on the main page.
***

You may skip to the data modality of your interest: [GEX and ATAC](#gex-and-atac) or [ARC](#arc).

# Setting up your environment for GEX, ATAC, and ARC workflow

> 📌 **Note**: This section works the same for either GEX or ATAC and has a few modifications for ARC which we note below. We will explain it with the GEX example but have all the tutorial files ready for ATAC and ARC for your convenience. 

### 1. Prepare GEX input files

For the GEX workflow, you will need to create a tab-separated file that contains the metadata and paths for your cellranger libraries called `libraries_list_GEX.tsv`. Here is the format:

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
batch	capture	sample	fastqs
1	L3	pbmc_unsorted_3k	00_TEST_DATA/pbmc_unsorted_3k/gex_L3
1	L4	pbmc_unsorted_3k	00_TEST_DATA/pbmc_unsorted_3k/gex_L4
```

#### Prepare ARC input files

For the ARC workflow, the input file is a little bit different. You will need to create a tab-separated file that contains the metadata and paths for to cellranger ARC [library csv files](https://www.10xgenomics.com/support/software/cell-ranger-arc/latest/analysis/running-pipelines/single-library-analysis#create-a-libraries-csv-file) (files that contain paths the ATAC and GEX FASTQ files). This file, which we will call `libraries_list_ARC.tsv` during this tutorial, follows the following format:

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

### 2. Setup config files


To start this workflow you will need a config file. You can generate a new one with the following command:

```bash
snakemake-run-cellranger --workflow GEX --get-default-config
```

By default, `snakemake-run-cellranger` will create a config file named `GEX_default_config.yaml` but if you want to personalize it, just add a name after the `--get-default-config` flag, like so:

```bash
snakemake-run-cellranger --workflow GEX --get-default-config GEX_config.yaml
```

Once generated, your config file by default will look like this:

```yaml
reference: /path/to/cellranger-reference
libraries_GEX: /path/to/libraries_list_GEX.tsv
HPC_mode: local
chemistry: auto
mempercore: ''
normalize: none
resources:
  mem_gb: 32
  tmpdir: ''
directories_suffix: none
directories:
  LOGS_DIR: 00_LOGS
  CELLRANGERGEX_COUNT_DIR: 01_CELLRANGERGEX_COUNT
  CELLRANGERGEX_AGGR_DIR: 02_CELLRANGERGEX_AGGR
```

### 3. Understanding GEX Config File Parameters

Now that we have a default config file, it is necessary to update it to fit your dataset and computational environment. Here are descriptions of each parameter:

#### Required Paths

These paths must be set correctly for `cellranger-snakemake` to run:

- **`reference`**: Path to the reference transcriptome for the data you are working with, built with [cellranger mkref](https://www.10xgenomics.com/support/software/cell-ranger/latest/tutorials/cr-tutorial-mr)
- **`libraries_GEX`**: Full path to the `libraries_list_GEX.tsv` file created in [Step 1](#1-prepare-gex-input-files)

#### Rule resources settings

- **`mem_gb`** set memory resources to be passed to all rules in the workflow
- **`tmpdir`**: adjust where snakemake will put `tmp` files. By default, we will run the python command `gettempdir()`

#### HPC Scheduler Settings

Configure these parameters based on your computing environment:

- **`HPC_mode`**: Set to `"slurm"`, `"pbs"`, `"sge"`, or `""` (empty string) for local execution
- **`mempercore`**: Amount of RAM (in GB) per CPU core (integer), or `""` (empty string) if running locally

> ⚠️ **Important**: If `HPC_mode` is empty (running locally), `mempercore` must also be empty.

#### Cell Ranger Count Settings

- **`chemistry`**: Specifies the assay configuration for [cellranger count](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-gex-count). Default is `auto` (recommended). See the [10x Genomics documentation](https://www.10xgenomics.com/support/software/cell-ranger/latest/resources/cr-command-line-arguments) for supported assay types.

- **`normalize`**: Normalization mode for the [cellranger aggr](https://www.10xgenomics.com/support/software/cell-ranger/8.0/tutorials/outputs/cr-outputs-aggr-outputs) step. Options are `"mapped"` or `"none"`. See [10x Genomics normalization docs](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-aggr#depth_normalization) for details.

#### Output Directory Organization

Customize where outputs are saved:

- **`directories_suffix`**: Add a common suffix to all output directory names (optional)
- **`directories`**: Customize names for `LOGS_DIR`, `CELLRANGERGEX_COUNT_DIR`, and `CELLRANGERGEX_AGGR_DIR`

---

### 4. Using the Tutorial Config File

For this tutorial, we've provided a pre-configured file: **`GEX_default_config_filled_out.yaml`**

Please `cp` it to a new file so you can modify it to your environment:

```bash
cp GEX_default_config_filled_out.yaml GEX_default_config_filled_out_test.yaml
```

#### Edit the Config File for Your System

Before running the workflow, you **must** update the `reference` path to match your environment:

Update the `reference` line with your actual path:
```yaml
# Change this:
reference: path/to/refdata-cellranger-arc-GRCh38-2024-A

# To your actual path, e.g.:
reference: /home/username/references/refdata-cellranger-arc-GRCh38-2024-A
```

#### Verify Your Config File

After editing, your config file should look something like this:
```bash
$ cat GEX_default_config_filled_out.yaml
```
```yaml
reference: /your/actual/path/to/refdata-cellranger-arc-GRCh38-2024-A  # ← Update this!
libraries_GEX: libraries_list_GEX.tsv
HPC_mode: 'slurm' # ← Update this if you want to use your HPC!
chemistry: ARC-v1
mempercore: 8
normalize: none
resources:
  mem_gb: 32
  tmpdir: ''
directories_suffix: none
directories:
  LOGS_DIR: 00_TEST_DATA/00_LOGS
  CELLRANGERGEX_COUNT_DIR: 00_TEST_DATA/01_CELLRANGERGEX_COUNT
  CELLRANGERGEX_AGGR_DIR: 00_TEST_DATA/02_CELLRANGERGEX_AGGR
```

> 📌 **Note**: The `chemistry` parameter is set to `ARC-v1` (instead of the default `auto`) to ensure compatibility with the multiome data from [PBMC from a Healthy Donor - No Cell Sorting (3k)](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-3-k-1-standard-2-0-0).

#### Optional: Adjust for Your HPC Environment

If you're not using SLURM or running locally:
```yaml
# For local execution (no HPC scheduler):
HPC_mode: ''
mempercore: ''

# For PBS:
HPC_mode: 'pbs'
mempercore: 8

# For SGE:
HPC_mode: 'sge'
mempercore: 8
```

***

# Running GEX or ATAC

### 1. Run a dry run

```bash
# Dry run
snakemake-run-cellranger --workflow GEX --config-file GEX_default_config_filled_out_test.yaml --dry-run
```

### 2. make a dag file

```bash
# Generate workflow DAG
snakemake-run-cellranger --workflow GEX --config-file GEX_default_config_filled_out_test.yaml --dag
```

### 3. Run the tool!

```bash
# Local execution
snakemake-run-cellranger --workflow GEX --config-file GEX_default_config_filled_out_test.yaml
```

### 4. Launching on HPC
```bash
# HPC variables
ACCOUNT=""
PARTITION=""

# HPC execution
snakemake-run-cellranger --workflow GEX \
                         --config-file GEX_default_config_filled_out_test.yaml \
                         --additional-params "--cluster 'sbatch -J {rule} --account=$ACCOUNT --partition=$PARTITION --ntasks=1 --cpus-per-task=12 --mem=40G' --jobs 10"
```

# Running ARC

### 1. Run a dry run

```bash
# Dry run
snakemake-run-cellranger --workflow ARC --config-file ARC_default_config_filled_out_test.yaml --dry-run
```

### 2. make a dag file

```bash
# Generate workflow DAG
snakemake-run-cellranger --workflow ARC --config-file ARC_default_config_filled_out_test.yaml --dag
```

### 3. Run the tool!

```bash
# Local execution
snakemake-run-cellranger --workflow ARC --config-file ARC_default_config_filled_out_test.yaml
```

### 4. Launching on HPC
```bash
# HPC variables
ACCOUNT=""
PARTITION=""

# HPC execution
snakemake-run-cellranger --workflow ARC \
                         --config-file ARC_default_config_filled_out_test.yaml \
                         --additional-params "--cluster 'sbatch -J {rule} --account=$ACCOUNT --partition=$PARTITION --ntasks=1 --cpus-per-task=12 --mem=40G' --jobs 10"
```

# Debugging

## Unlocking a directory

Sometimes is a snakemake workflow ends prematurely, `snakemake` will lock the directory and you will get a message like this: 

```bash
Error: Directory cannot be locked. This usually means that another Snakemake instance is running on this directory. Another possibility is that a previous run exited unexpectedly.
```

You can fix this by using the `--additional-params` command, which passes snakemake arguments directly to snakemake. 

Run the following command to unlock the directory so you can restart the workflow.

```bash
snakemake-run-cellranger --workflow ARC --config-file ARC_default_config_filled_out_test.yaml --additional-params="--unlock"
```
