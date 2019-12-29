It is important to maintain the json structure after the edits, otherwise the analysis will fail. 
In this page we will add notes to the defaul json file explaining how a real file would be edited. 

This is the default json file coming from the Docker container, with notes:
```
[ 
   { 
      "sessionName":"stim5v04",
      "analyze":[ 
         { 
            "Type":"aprf"
         }
      ],
      "resultParams":[ 
         { 
            "name":"Centerx0"
         },
         { 
            "name":"Centery0"
         },
         { 
            "name":"Theta"
         },
         { 
            "name":"sigmaMinor"
         },
         { 
            "name":"sigmaMajor"
         }
      ],
      "shortenParamNames":true,
      "doTSeries":false
   }
]
```