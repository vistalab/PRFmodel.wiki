# prf-Validation Framework User Guide

[3 Main components of prf-Validation](https://github.com/vistalab/PRFmodel/blob/master/figures/workflow_LowLevel-Page-1%20(2).png)


## Requirements
* Docker (or Singularity) installed in the machine being used to run the analysis. 
* Text editor to edit the configuration json files.
* Select base directory, BIDS folder will be written here (we will call it `basedir` here, but typically it will be something like  `~/username/prfvalidation`).

## How to install
* prf-Synthesize:           `docker pull garikoitz/prfsynth`
* prf-Analyze:
   * prf-Analyze-afni:       `docker pull garikoitz/prfanalyze-afni`
   * prf-Analyze-vista:      `docker pull garikoitz/prfanalyze-vista`
   * prf-Analyze-analyzePRF: `docker pull garikoitz/prfanalyze-aprf`
   * prf-Analyze-popeye:     `docker pull garikoitz/prfanalyze-popeye`
* prf-Report:               `docker pull garikoitz/prfreport`

## How to run
This instructions are for the Docker version. If you want to run the code interactively in Matlab, git clone this repository and follow this guide. 

### prf-Synthesize
The prf-Synthesize container takes two inputs.  The first is the name of a JSON parameter file used as input, and the second is the output directory.  The output file names are assigned automatically by the container.

```
docker run --rm -it \
        -v empty:/flywheel/v0/input/config.json \
        -v basedir:/flywheel/v0/output \
        garikoitz/prfsynth
```
This will generate the a template file in `basedir`, called `defaultParams_ToBeEdited.json`. 
Here [instructions](https://github.com/vistalab/PRFmodel/wiki/prf-Synthesize:-how-to-edit-json-file)  for editing the default config json file.

Once the json file has been edited (for example to `myTest1.json`), run the same command but substituting the word empty with absolute path to the file. 

```
docker run --rm -it \
        -v basedir/myTest1.json:/flywheel/v0/input/config.json \
        -v basedir:/flywheel/v0/output \
        garikoitz/prfsynth
```
After the Docker container finishes the execution, there will be a new folder called `BIDS` in the output directory. Inside this folder, the 3 main files are organized according the BIDs guidelines. The nifti file with the BOLD time series will be in the `subject/session` directory, the stimulus in the Stimulus directory and the json file with the parameters used to generate each BOLD time series in the `derivatives/prfsynth/subject/session` directory.  The nifti with the BOLD time series is a 1D nifti file containing the synthetic BOLD time series. The stimulus file is a nifti file with the stimuli, required as input to solve the synthetic BOLD series. The json file contains all the parameters used when synthesizing the BOLD time series (i.e. there will be one json entry per each one of the voxels in the nifti).


### prf-Analysis

```
docker run --rm -it \
        -v $2:/flywheel/v0/input/config.json \
        -v $3:/flywheel/v0/output \
        garikoitz/prfsynth
```
Here [instructions](https://github.com/vistalab/PRFmodel/wiki/prf-Analyze:-how-to-edit-json-file) for editing the default config json file.


### prf-Report

```
docker run --rm -it \
        -v $2:/flywheel/v0/input/config.json \
        -v $3:/flywheel/v0/output \
        garikoitz/prfsynth
```
Here [instructions](https://github.com/vistalab/PRFmodel/wiki/prf-Report:-how-to-edit-json-file)  for editing the default config json file.

