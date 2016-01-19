## JSON data structure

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

<pre><code>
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
</code></pre>
