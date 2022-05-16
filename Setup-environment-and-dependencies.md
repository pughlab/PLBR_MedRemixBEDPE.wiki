## Setup environment and dependencies

### 1. conda create env

*if on H4H cluster, go on build node with internet access*
```{bash}
salloc -c 1 -p build -t 2:0:0 --mem 4G
```

go to cloned repo
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/
```

create conda env
```{bash}
conda create --name MedRemixBEDPE -c bioconda -c conda-forge snakemake=7.6.2 python=3.9.12 mamba=0.23.1 pysam=0.19.0
```

### 2. install dependencies via Snakemake

activate just created conda env
```{bash}
conda activate base
conda activate MedRemixBEDPE
```

execute 'update_conda.sh' script
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/
bash ./update_conda.sh
```

- note:
  - this will take approximately 30min
  - check all conda env installed correctly by Snakemake by going to `cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/.snakemake/conda/`

### 3. manually install 'countreg' R package

(this package cannot be installed via Snakemake, have to install manually)

go to '.snakemake/conda/' directory
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/.snakemake/conda/
```

find which [hash].yaml file correspond with env 'cfmedip_r'
```{bash}
## for example
less ad724fd57bfcbe68eb00cff86929887f.yaml
## showing
name: cfmedip_r
channels:
  - conda-forge
  - bioconda
dependencies:
  - readline=8.0
  - r-devtools=2.4.3
...
```

activate this 'cfmedip_r' env
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/.snakemake/conda/
conda activate ./ad724fd57bfcbe68eb00cff86929887f
```

call R
```{bash}
R
# R version 4.0.3 (2020-10-10) -- "Bunny-Wunnies Freak Out"
# ...
```

install 'countreg'
```{r}
> install.packages("countreg", repos="http://R-Forge.R-project.org")
# trying URL 'http://R-Forge.R-project.org/src/contrib/countreg_0.2-1.tar.gz'
# ...
# * DONE (countreg)
```

### 4. setup slurm profile to run pipeline on cluster

go to example_slurm_profile/ directory
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/example_slurm_profile/
```

make snakemake slurm profile directory if doesn't exist
```{bash}
mkdir -p $HOME/.config/snakemake/slurm
```

copy over slurm profile config
```{bash}
cp config.yaml $HOME/.config/snakemake/slurm
```

### 4. edit `env.sh` file

go to workflow/ directory
```{bash}
cd /path/to/some/directory/PLBR_MedRemixBEDPE/workflow/
```
edit env.sh
```{bash}
## locate conda's 'activate' path,
## and make sure env name is 'MedRemixBEDPE'
source /cluster/home/username/bin/miniconda3/bin/activate MedRemixBEDPE
```