## Run toy example

### 1. edit `samplesheet_cfmedip_2toys_fastq.csv` file

go to example_samplesheets/ directory
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/example_samplesheets/
```
edit `samplesheet_cfmedip_2toys_fastq.csv` file - replace '/path/to/some/directory/' with where you downloaded the 'PLBR_MedRemixBEDPE' repo
```{bash}
sample_name,library_index,read_in_pair,path
toy01,1,1,/path/to/some/directory/PLBR_MedRemixBEDPE/toy_files/toy01_lib1_R1.fastq.gz
toy01,1,2,/path/to/some/directory/PLBR_MedRemixBEDPE/toy_files/toy01_lib1_R2.fastq.gz
toy02,1,1,/path/to/some/directory/PLBR_MedRemixBEDPE/toy_files/toy02_lib1_R1.fastq.gz
toy02,1,2,/path/to/some/directory/PLBR_MedRemixBEDPE/toy_files/toy02_lib1_R2.fastq.gz
```

### 2. edit `config.yml` file

go to workflow/ directory
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/
```
edit `config.yml` file
```{bash}
## snakemake config file
...
  ## full path to bam2bedpe helper scripts
  src_dir: /full/path/to/PLBR_MedRemixBEDPE/workflow/src/bam2bedpe_scripts/    <-- replace '/full/path/to/' with appropriate path

  ## full path to directory with picard.jar
  picard_dir: /full/path/to/picard/2.10.9    <-- find picard.jar and replace path

  ## path to conda activate
  conda_activate: /full/path/to/bin/miniconda3/bin/activate    <-- replace '/full/path/to/bin/' with appropriate path

  ## conda env
  conda_env: MedRemixBEDPE    <-- make sure conda env name is 'MedRemixBEDPE'

data:
  # This is the directory which will contain all of the pipeline's output.
  base_path: /full/path/to/base_path/    <-- replace with path to output directory for toy example run
...
    bwa_index: /full/path/to/BWA_index/hg38_F19K16_F24B22    <-- replace '/full/path/to/' with appropriate path
    bsgenome:
      human: '/full/path/to/bsgenome/BSgenome.Hsapiens.UCSC.hg38'    <-- replace '/full/path/to/' with appropriate path
      arabidopsis: '/full/path/to/bsgenome/BSgenome.F19K16.F24B22'    <-- replace '/full/path/to/' with appropriate path
...
    barcodes: '--blist /full/path/to/barcode_idt.txt'    <-- replace '/full/path/to/' with appropriate path
...
  cohorts:
    toy_run:
      samplesheet: /full/path/to/PLBR_MedRemixBEDPE/example_samplesheets/samplesheet_cfmedip_2toys_fastq.csv    <-- replace '/full/path/to/' with appropriate path
...
```

### 3. run toy example locally

go to workflow/ directory
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/
```
activate 'MedRemixBEDPE' conda env
```{bash}
conda activate MedRemixBEDPE
```
run Snakemake pipeline locally
```{bash}
snakemake --use-conda --cores 1 -p --configfile ./config.yml
```
run logs populated in terminal

### 4. run toy example on cluster

go to workflow/ directory
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/
```
edit `launch.sh` SLURM email
```{bash}
...
#SBATCH --mail-user=some.body@somewhere.ca
...
```
run on cluster
```{bash}
sbatch launch.sh
```
view run logs in `.../PLBR_MedRemixBEDPE/workflow/logs_slurm/...`
run logs are organized by Snakemake rule when ran on cluster