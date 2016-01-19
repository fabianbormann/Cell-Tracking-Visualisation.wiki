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
        | :---------------------: |:--------:|:----------------|
        | /clear/database         | GET      | Removes all Experiments, Paths and Properties models.                 |
        | /                       | GET      | Renders the workspace.jade                |
        | /:id                    | GET      | Renders the specific (id) experiment.jade            |
        | /path/:path/:experiment | GET      | Returns a path from database matches with path and experiment id                 |
        | /path/filter            | POST     | Applies a filter to all paths and return the filtered path id                 |

    * index.js

        | Route                   | Method   | Function         | 
        | :---------------------: |:--------:|:----------------|
        | /        | GET  | Renders the title page (index.jade)|
        | /upload  | GET  | Renders the upload.jade |
        | /upload  | POST | Creates a new experiment and manages the uploaded data (organise folders and subfolders)  |
- /views
    
    * layout.jade
    
        The layout.jade contains the basic structure and the menu. Every other jade file use the `extends layout`
        line to extend the layout file. The line `block content` append the code below to the content block in the layout.jade.

    * experiment.jade

        This file holds the experiment video frame, menu, toolbar and filter.
        All settings will be forwarded by `/experiments/:id` route.

    * index.jade

        index.jade is the title page and provides basic information.

    * info.jade

        This file is only rendered if a upload finished successful. 

    * upload.jade

        upload.jade provides the user upload form.

    * workspace.jade

        Renders a list of links to all experiments.