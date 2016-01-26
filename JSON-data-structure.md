The upload function expect a special data structure to build an
internal MongoDB model.

###mydata.zip
***

- images/
    - contrast 1

              frame001.png

              frame002.png

              ...

              frameXYZ.png
    - contrast 2

              ...
    - contrast n

- frames/
        frame001.json
    
        frame002.json

        ...

        frameXYZ.json
- adjacencylist.json

- experiment.json

- paths.json

- pathsProperties.json

***
####frameXYZ.json

```javascript
{
  "id": (Number), 
  "number_of_objects": (Number), 
  "cells": [
    [
      {
        "id": (Number), 
        "centroid": {
          "y": (Number), 
          "x": (Number), 
          "z": (Number)
        }, 
        "path": [
          (Number)
        ], 
        "boundingbox": {
          "zl": (Number), 
          "yl": (Number), 
          "xl": (Number), 
          "xr": (Number), 
          "yr": (Number), 
          "zr": (Number)
        }, 
        "mask": (String 'Base64'), 
        "compactness": (Number), 
        "length": (Number), 
        "size": (Number), 
        "perimeter": (Number)
      }
    ],
    [
     {
        ...
     },
     ...
    ],
   ...
  ]
} 
```

####experiment.json
***
```javascript
{
  "experiment":{
    "date":"dd-mm-yyyy",
    "tracks": (Number),
    "number_of_objects": (Number),
    "frames": (Number),
    "resolution":{
      "y": (Number),
      "x": (Number),
      "z": (Number)
    },
    "framesize":{
      "y": (Number),
      "x": (Number),
      "z":0 // currently only z: 0 is supported
    },
    "flagnames":[
      "validated",
      "corrected",
      "begin",
      "border_begin",
      "lost_begin",
      "end",
      "border_end",
      "lost_end",
      "mitosis_candidate",
      "mitosis",
      "death",
      "merged"
    ]
  }
}
```

####adjacencylist.json
***
```javascript
{
  "0": {
    "suc": [Array(Number)], // successors = children (mostly 2) 
    "pre": [Array(Number)]  // predecessor = parents (mostly 1 but [] is also possible)
  },
  "1": {
    "suc": [Array(Number)],
    "pre": [Array(Number)]
  },
  "2": {
    "suc": [Array(Number)],
    "pre": [Array(Number)]
  },

  {
      ...
  },

  "n": {
    "suc": [Array(Number)],
    "pre": [Array(Number)] 
  }
}
```

####paths.json
***
```javascript
{
    "paths": [
        {
            "id": Number,
            "predecessors": [Array(Number)],   // Predecessors ids [] is possible
            "successors": [Array(Number)],     // Successors ids [] is possible
            "cells": [                         // Cell list containing objects holding frame and cell id
                {
                    "cellid": Number,
                    "frameid": Number
                },
                {
                    "cellid": Number,
                    "frameid": Number
                },
                {
                    ....
                }
            ]
        },
        { 
            ... 
        }
}
```

####pathsProperties.json

Path properties are used to get cell trees by apply a filter like ```meanspeed < 1```
[The implementation](https://github.com/fabianbormann/Cell-Tracking-Visualisation/blob/master/routes/experiments.js#L65) of the filter function is a simple mongodb query.
 
***
```javascript
{
    "paths": [
        {
            "length": Number,
            "edist": Number,        // euclidean distance
            "adist": Number,        // algebraic distance
            "msd": Array(Number),   // mean square displacement
            "angle": Number,
            "speed": Array(Number),
            "meanspeed": Number,
            "directness": Number,
            "fmi": Array(Number),
            "displacement": Array(Number),
            "flags": Array(Number),
            "coordinates": [{         // Array of cell centroids position
                    "y": Number,
                    "x": Number
                 },
                 {
                     ...
                 }
            ]
        },
        { 
            ... 
        }
}
```