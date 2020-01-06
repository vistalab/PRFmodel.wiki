This is the list of pRF analysis tool implementations that we could gather. If you develop a new pRF analysis tool or know another tool not on this list, please send us a note and we will update. 

| Project Name | Code repository  | Our container implementation |
| ------------- | ------------- |------------- |
| mrVista  | github.com/vistalab/vistasoft  | hub.docker.com/repository/docker/garikoitz/prfanalyze-vista  | 
| analyzePRF  | github.com/kendrickkay/analyzeprf  | hub.docker.com/repository/docker/garikoitz/prfanalyze-aprf |
| AFNI  | github.com/afni/afni  | hub.docker.com/repository/docker/garikoitz/prfanalyze-afni  | 
| Popeye  | github.com/kdesimone/popeye  | hub.docker.com/repository/docker/garikoitz/prfanalyze-popeye |
| BayesPRF  | github.com/pzeidman/BayespRF  |
| SamSrF 6  | osf.io/2rgsm/  |
| University of Washington  | github.com/kellychang4/pRF  |
| mrTools  | gru.stanford.edu/doku.php/mrTools/tutorialsprf  |
| DeepPRF  | www.biorxiv.org/content/10.1101/732990v1  |


## Docker and Singularity
The containers can be used with Docker or Singularity. This is an example command line to convert from Docker to Singularity:
```
singularity build container_name.sif docker://garikoitz/container_name:tag
```

