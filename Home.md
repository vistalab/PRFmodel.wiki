# PRFmodel wiki

## How to install
* prf-Synthesize: `docker pull garikoitz/prfsynth`
* prf-Analyze:
   * prfanalyze-afni: `docker pull garikoitz/prfanalyze-afni`
   * prfanalyze-afni: `docker pull garikoitz/prfanalyze-vista`
   * prfanalyze-afni: `docker pull garikoitz/prfanalyze-aprf`
   * prfanalyze-afni: `docker pull garikoitz/prfanalyze-popeye`
* prf-Report: `docker pull garikoitz/prfreport`

## How to run
* prf-Synthesize


docker run --rm -it \
        -v $2:/flywheel/v0/input/config.json \
        -v $3:/flywheel/v0/output \
        garikoitz/prfsynth:$1 $4



## How to edit the configuration json files. 
* [prf-Synthesize](https://github.com/vistalab/PRFmodel/wiki/prf-Synthesize:-how-to-edit-json-file)
* [prf-Analyze](https://github.com/vistalab/PRFmodel/wiki/prf-Analyze:-how-to-edit-json-file )
* [prf-Report](https://github.com/vistalab/PRFmodel/wiki/prf-Report:-how-to-edit-json-file )
