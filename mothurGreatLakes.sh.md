A shell script with SLURM directives to run Mothur 16S microbiome analysis jobs on the UM ARC Great Lakes (GL) cluster with minimal user intervention.

This script is specifically tailored for running by members of the Dickson Lab but can easily be tweaked for alternative uses. This script follows Pat Schloss' Mothur [MiSeq_SOP](https://www.mothur.org/wiki/MiSeq_SOP) very closely.


## Setup

Following steps are general suggestions and recommendations for setting up to run this script. If you are reading this for the first time, be sure to check out the [Dependencies](#dependencies) section below. Alternatives for setting up to run this job are almost always possible and users are encouraged to use tools that work for them best.

1. Copy the folder with `*.fastq.gz` files on the Scratch filesystem on the Great Lakes cluster. Mothur often needs renaming of the fastq files before running but that is being taken care of by this script by replacing all hyphens to underscores in filenames. Options for transfer include the following.

   - With sftp clients like FileZilla over `xfer` (transfer) node on GL.
   - With `rsync` over ssh with the `xfer` node on GL.
   - Via the Globus transfer service.

2. Log in to the GL cluster and navigate to your Scratch space. Make a new directory and go inside it.

3. Pull this script from the GitHub repository and execute with `sbatch`. This can be done with the following commands.

```
$ wget https://raw.githubusercontent.com/piyuranjan/DicksonLabScripts/main/mothurGreatLakes.sh
$ sbatch --export=ALL,FQDIR="<Relative/Path/To/Fastq/>" -J <nameForMothurJob> mothurGreatLakes.sh
```


## Usage

```
sbatch --export=ALL,FQDIR="<Relative/Path/To/Fastq/>" \
       --job-name=<nameForMothurJob> mothurGreatLakes.sh

Options:
--export=ALL,<key1>=<value1>,<key2>=<value2>,...
    FQDIR="<Path/To/FastQ.gz>"    Path to gzipped fastq files. Default: PWD
                                    User override strongly suggested!
                                    Folder with raw data (*.fastq.gz) should be kept
                                    separate from where mothur analysis is performed.
    MOTHUROUTPREFIX=<Prefix>      Prefix for all mothur generated files.
                                    Default: $SLURM_JOB_NAME
                                    Modification of --job-name is preferred.
    PROC=<#processors>            Processors to run mothur with. Default: 10
                                    This is set by Slurm statements by default and
                                    is preferred setting that way.
    SILVAPATH=<Path/To/SilvaDB>   Path to Silva alignment.
                                    Default: /nfs/turbo/umms-rodickso/Databases/MothurDB/SilvaV132/silva.nr_v132.regionV4.align
    RDPREFPATH=<Path/To/RDP/Ref>  Path to RDP fasta alignment.
                                    Default: /nfs/turbo/umms-rodickso/Databases/MothurDB/RDP16/trainset16_022016.rdp.fasta
    RDPTAXPATH=<Path/To/RDP/Tax>  Path to RDP taxonomy file.
                                    Default: /nfs/turbo/umms-rodickso/Databases/MothurDB/RDP16/trainset16_022016.rdp.tax
-J --job-name=<jobName>           Slurm directive for job name. Default: mothurGL
                                    User override strongly suggested!
                                    Only use alphanumeric and underscores
                                    (don't use hyphens).
-c --cpus-per-task=<#processors>  Slurm directive for number of processors for
                                    the job. Default: 10

Any other Slurm directive can be changed during job submission with sbatch.
```


## Examples

### Newbie

Submit a batch of fastq.gz from a 16S Illumina run; recommended only for a small run.

```
$ sbatch mothurGreatLakes.sh
```
### Techie

Submit a batch of fastq.gz from a large 16S Illumina run.

```
sbatch --export=ALL,FQDIR="../MiSeq_M02127_2019/" -J ardsLungs mothurGreatLakes.sh
```
### Expert

Use a full node (36 cores) for the run.

```
sbatch --export=ALL,FQDIR="../MiSeq_M02127_2019/" -J ardsLungs -c 36 mothurGreatLakes.sh
```
### Wizard

I can pull the best out of it.

```
sbatch --export=ALL,FQDIR="../MiSeq_M02127_2019/" -J ardsLungs -c 18 --mem 20G \
       -a rodickso99 -p largemem -t 6:00:00 mothurGreatLakes.sh
```


## Input

This script is made to process the V3-V4 region of the bacterial 16S sequences from microbial communities, sequenced on an Illumina platform. As such, it will need the FastQ files that come out of the sequencing machine in Gzipped format. Multiple samples should be sequenced paired-ended on an Illumina instrument which will generate a single folder with a forward and a reverse pair file corresponding to each sample in the analysis.

The script is pre-configured to pull-in all information that it needs but users can make choices or custom overrides with **export variables** to better support their use case. After these modifications, users are free to override any SLURM/SBATCH directive on the command line while submission. If the SLURM overrides become a regular addition, I would recommend looking inside the script and making changes once in for all.


## Output

Once the cluster job finishes, it will prepare the following four files as output along with all the intermediate and original files generated by the `mothur` program during execution in a folder under the Working Directory (`$PWD/ResultFiles` by default). The `<prefix>` in the filenames below comes from the job name selected during `sbatch` execution.

- `<prefix>.shared`
- `<prefix>.cons.taxonomy`
- `<prefix>.rep.fasta`
- `<prefix>.log`

Users can choose to save just these four files. The `<prefix>.log` file is a direct copy of the mothur log with finishing log information. This log will demonstrate the exact steps that were taken during the analysis.


## Dependencies

- Mothur package
- Silva dataset
- RDP dataset

### Mothur installation

This script assumes the latest version of the Mothur package is installed via the `conda` package manager in the environment `envMothur`. If you are not following the same technique, please adjust the `mothur` executable identification in the script accordingly or have `mothur` available to system `PATH` before submission of the job with `sbatch`. This script requires that the `mothur` command is available in environment `PATH` on execution. Any alternative to the `mothur` installation will be picked up by the script as long as the `mothur` command is available in the environment at the job submission.

At the time of development of this script, `mothur` version was 1.42.3.

If you are looking to follow the `conda` technique, please install and setup `conda` with the Bioconda repository according to this [link](https://bioconda.github.io/user/install.html). Once you have `conda` setup, please follow these commands to make sure you have the `mothur` package working.
```
$ conda update -n base conda
$ conda create -n envMothur mothur
$ conda activate envMothur
$ which mothur
$ mothur -v
```
Depending on your installation options, you will see a `(base)` environment activating first, which remains active constantly. After creating and activating the new environment, you will see `(envMothur)` as your active environment. In this environment, `mothur -v` command should work.

### Silva database

The location for the most up to date silva database for the Dickson lab is in the Turbo drive at `/nfs/turbo/umms-rodickso/Databases/MothurDB/SilvaV132`.

If you are using it outside of the Dickson Lab, you will need to follow Pat Schloss' [MiSeq_SOP](https://www.mothur.org/wiki/MiSeq_SOP) to get the latest version of the mothur formatted Silva database.

### RDP database

The location for the most up to date RDP database for the Dickson lab is in the Turbo Drive at `/nfs/turbo/umms-rodickso/Databases/MothurDB/RDP16`.

If you are using it outside of the Dickson Lab, you will need to follow Pat Schloss' [MiSeq_SOP](https://www.mothur.org/wiki/MiSeq_SOP) to get the latest version of the mothur formatted RDP database files.

---

Source: <https://github.com/piyuranjan/DicksonLabScripts/blob/main/mothurGreatLakes.sh>

Wiki: <https://github.com/piyuranjan/DicksonLabScripts/wiki/mothurGreatLakes.sh>

