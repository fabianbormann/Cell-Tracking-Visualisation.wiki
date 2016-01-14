## Development Documentation

### Important files and directories

- server.js

    This file is the centerpiece of this Node.js application. 
    It includes express, which is used to bind functions to URLs like:
    `app.get('/experiments/:id', experiments.findById);`
    
    Now all GET requests for http://localhost:3000/experiments/209 will execute the function findById(req, res) with req.params.id = 209.

    All functions can be found in it's route defined by `var experiments = require('./routes/experiments');` at the top of server.js.

    Finally the server.js file starts a HTTP Server by it's function `app.listen(3000);`, where 3000 is the defined port.

- /routes

- /views