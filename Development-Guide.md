## Development Documentation

### Important files and directories

- app.js

    This file is the centerpiece of this Node.js application. 
    It includes express, which is used to bind functions to URLs like:
    `router.get('/experiments/:id', function(req, res){ ... });`
    
    Now all GET requests for http://localhost:3000/experiments/209 will execute the anonym function(req, res) with req.params.id = 209.

    Every function can be found in it's route included by 
    `var experiments = require('./routes/experiments.js');` and
    `var index = require('./routes/index.js');` at the top of app.js.

    Finally the app.js file starts a HTTP Server by it's function `app.listen(3000);`, where 3000 is the defined port.

- /routes
   
    This files exports a router module which are bind by `app.use('/experiments', experiments);` in app.js.
    All functions in experiments.js e.g. `router.post('/path/filter', function(req, res) { ... }` are accessible   
    via /experiments prefix (like /experiments/path/filter).

    * experiments.js

        | Route                   | Method   | Function         | 
        | :---------------------: |:--------:|:----------------:|
        | /clear/database         | GET      |                  |
        | /                       | GET      |                  |
        | /:id                    | GET      |                  |
        | /path/:path/:experiment | GET      |                  |
        | /path/filter            | POST     |                  |

    * index.js
- /views
    
    * layout.jade

    * experiment.jade

    * index.jade

    * info.jade

    * upload.jade

    * workspace.jade