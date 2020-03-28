# prf-Validation Framework User Guide

![3 Main components of prf-Validation](https://github.com/vistalab/PRFmodel/blob/master/figures/workflow_LowLevel-Page-1%20(2).png)


## How to install

### Requirements
* Docker (or Singularity) installed in the machine being used to run the analysis. 
* Text editor to edit the configuration json files.
* Select a base directory, a folder called BIDS will be automatically created here. We will call it `basedir`. We recommend to create a variable with the full path (Docker requires full paths to be passed), such as:
```
mkdir /Users/myusername/testFolder
export basedir=/Users/myusername/testFolder
cd $basedir
```

### Install docker containers

* prf-Synthesize:            `docker pull garikoitz/prfsynth`
* prf-Analyze:
   * prf-Analyze-afni:       `docker pull garikoitz/prfanalyze-afni`
   * prf-Analyze-vista:      `docker pull garikoitz/prfanalyze-vista`
   * prf-Analyze-analyzePRF: `docker pull garikoitz/prfanalyze-aprf`
   * prf-Analyze-popeye:     `docker pull garikoitz/prfanalyze-popeye`
* prf-Report:                `docker pull garikoitz/prfreport`

## How to run
This instructions are for the Docker version. If you want to run the code interactively in Matlab, git clone this repository and follow this guide. 

### prf-Synthesize
The prf-Synthesize container takes two inputs.  The first is the name of a JSON parameter file used as input, and the second is the directory where the BIDS directory will be written ($basedir). The first step of the installation is to create the JSON parameter file and the BIDS directory.

You do this by running the following command: 

```
docker run --rm -it \
        -v empty:/flywheel/v0/input/config.json \
        -v $basedir:/flywheel/v0/output \
        garikoitz/prfsynth
```
This will generate a template file in `$basedir`, called `prfsynth-config-defaults.json`. 

Next, you should rename the JSON file so that it reflects the current calculations, for example:
```
mv prfsynth-config-defaults.json prfsynth_sub-001_sess-20200320.json
```
Next, use a simple text editor to change the subject name and the session name in the config file. In general, you can change many of the synthesize parameters ([instructions](https://github.com/vistalab/PRFmodel/wiki/prf-Synthesize:-how-to-edit-json-file)). But for this example, just changing the subject name and session name is enough.

Now you can execute this command:
```
docker run --rm -it \
        -v $basedir/prfsynth_sub-001_sess-20200320.json:/flywheel/v0/input/config.json \
        -v $basedir:/flywheel/v0/output \
           garikoitz/prfsynth
```
After the Docker container finishes the execution, there will be a new folder called `BIDS` in the output directory. Inside this folder, the 3 main files are organized according the BIDs guidelines. The directory tree will look like:

<p align="center">
<img src="https://github.com/vistalab/PRFmodel/wiki/images/BIDStree.png">
</p>

The directory tree has a number of folders that comply with the BIDS format.  The synthesized data are contained in the NIfTI file in the folder `sub-001/ses-20200320/func`.  There are several sidecars in this folder as well.  The stimulus is represented in the NIfTI file in the folder `stimuli`.  The file deep in the `derivatives` directory contains the parameters that are used for each simulated voxel (prf-synthesis can simulate multiple voxels in a single run).  As you work through the analysis, the derivatives folder will contain many additional files.

Instead of using the docker command every time, we prepared a `bash script` you can download from the repository in `PRFmodel/gear/prfsynth/run_prfsynth.sh`.


### prf-Analyze
There is one Docker container for every tool, and it needs to be installed separately. 

The procedure is similar to prfsynth: 
1. Run it empty to obtain the config json
```
docker run --rm -it \
      -v $basedir:/flywheel/v0/input \
      -v empty:/flywheel/v0/input/config.json \
      -v $basedir:/flywheel/v0/output \
      garikoitz/prfanalyze-vista
```
2. Edit the config json
```
mv prfanalyze-config-default.json prfanalyze-vista-config_sub-001_sess-20200320.json
```
3. Run the Docker container
```
docker run --rm -it \
      -v $basedir:/flywheel/v0/input \
      -v $basedir/prfanalyze-vista-config_sub-001_sess-20200320.json:/flywheel/v0/input/config.json \
      -v $basedir:/flywheel/v0/output \
      garikoitz/prfanalyze-vista
```


Here [instructions](https://github.com/vistalab/PRFmodel/wiki/prf-Analyze:-how-to-edit-json-file) for editing the default config json file. 

We provide a bash script to run all prfanalyze-tool-s as well, please download it from `PRFmodel/gear/prfanalyze/prfanalyze.sh`. The manual for the script can be obtained inline with the following command:
```
./prfanalyze.sh --help
```
An example call of the function would like this:
```
./prfanalyze.sh vista $basedir $basedir/prfanalyze-vista-config_sub-001_sess-20200320.json
```


### prf-Report

```
docker run --rm -it \
        -v $2:/flywheel/v0/input/config.json \
        -v $3:/flywheel/v0/output \
        garikoitz/prfsynth
```
Here [instructions](https://github.com/vistalab/PRFmodel/wiki/prf-Report:-how-to-edit-json-file)  for editing the default config json file.

