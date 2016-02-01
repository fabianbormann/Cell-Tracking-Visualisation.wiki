## Prerequisites

- Your favorite text editor  - I recommend [Sublime Text 3](https://www.sublimetext.com/)

- JavaScript basics. If you're feeling not familiar with JavaScript don't worry: Just visit [w3schools.com Javascript Tutorial](http://www.w3schools.com/js/default.asp) and come back later.

- Read the wiki to understand the directory structure

- Fork the Cell-Tracking-Visualization [Repository on GitHub](https://github.com/fabianbormann/Cell-Tracking-Visualization/)

- Clone your own fork of Cell-Tracking-Visualization locally
```bash
cd ~/yourWorkspace
git clone https://github.com/[[ your username ]]/Cell-Tracking-Visualization/
npm install
```
## Task description

In context of this tutorial we want to implement a new feature which will be execute by clicking a button.
The feature itself will run through all cell trees and color the cells from dark to light blue depends on the depth of its tree.

## Implementation

### Getting Started 

You need a running Node.js service like ```node app.js``` for development but if you now edit e.g. the app.js file you won't see any changes in your browser during runtime, because you need to kill and restart the Node.js server. So it can be useful to install ```nodemon``` which observes changes in your files and restart the Server automatically.

```bash
sudo npm install -g nodemon
```

Now just start the server by calling

```bash
nodemon app.js
```

### Get the trees 

You need to expand the REST-API to a function which returns an array contains the id and depth of all trees.

So you have to open the ./routes/experiment.js file which contains all functions associated with the experiment view. Scroll down the line 

```javascript 
module.exports = router;
```

and add a new function above.

```javascript 
router.post('/get/depth', function(req, res) {
	
});
```

This empty function is now bond to ```http://localhost:3000/experiments/get/depth``` ```(Method == POST)```  and it's parameters are the incoming **req**uest and it's own **res**ponse.

The database models can be found in the ```./models``` folder. The ```Property.js``` file holds the definition of the path properties in the database.

```javascript
var propertySchema = mongoose.Schema({
    path_id: String,
    experiment_id: String, 
    length: Number, 
    edist: Number, 
    adist: Number, 
    msd: [Number],
    angle: Number, 
    speed: [Number],
    meanspeed: Number, 
    directness: Number, 
    fmi: [Number], 
    displacement: [Number], 
    flags: [Number], 
    coordinates: Array,
});
``` 

We want to get all properties, but only the path_id and it's length are important for our application case.
So we need to add the following code:

```javascript
router.post('/get/depth', function(req, res) {
	Property.find({}, {path_id : 1, length: 1}, function(error, paths) {
        if(err) {
            throw err;
        res.send(paths);
    });
})
```  

```Property.find({}, {path_id : 1, length: 1}, function(error, paths) { ... } );``` will find all properties because the first parameter (limitations) is an empty object. But it will only returns the keys ```path_id``` and ```length``` (defined with the second parameter) and after that the callback function will be executed.
