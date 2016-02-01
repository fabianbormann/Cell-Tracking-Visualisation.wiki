## Prerequisites

- Your favorite text editor  - I recommend [Sublime Text 3](https://www.sublimetext.com/)

- JavaScript basics. If you're feeling not familiar with JavaScript don't worry: Just visit [w3schools.com Javascript Tutorial](http://www.w3schools.com/js/default.asp) and come back later.

- Read the wiki to understand the directory structure

- Fork the Cell-Tracking-Visualization [Repository on GitHub](https://github.com/fabianbormann/Cell-Tracking-Visualisation/)

- Clone your own fork of Cell-Tracking-Visualisation locally
```bash
cd ~/yourWorkspace
git clone https://github.com/[[ your username ]]/Cell-Tracking-Visualisation/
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

### Get the trees (back end)

You need to expand the REST-API to a function which returns an array contains the id and depth of all trees.

So you have to open the ./routes/experiment.js file which contains all functions associated with the experiment view. Scroll down to the line 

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

The function ```Property.find({}, {path_id : 1, length: 1}, function(error, paths) { ... } );``` will find all properties because the first parameter (limitations) is an empty object. But it will only returns the keys ```path_id``` and ```length``` (defined with the second parameter) and after that the callback function will be executed.
For more information about the mongoDB syntax please visit [mongodb.org](https://docs.mongodb.org/manual/reference/method/db.collection.find/). An finally the paths and it's depth will be returned with the response. So we finished the back end "work".

### Get the trees (front end)

Now we will implement a Button to use our new feature and handle the returned data to color the cells.
Everything which have to do with front end are placed in the ./views directory. So open the ```experiment.jade``` which extends the ```layout.jade``` and contains all html elements visible at ```http://localhost:3000/experiments/[[ experiment_id ]]```. 

Jade is a language that improves the readability and minimizes the size of a html document. It removes the classic tags (open and close) and works via indentations like Python. It uses the jquery like access syntax for ids and classes. For example the code:
```jade
h1#headline.red hello
```
is rendered to 
```html
<h1 id="headline" class="red">
   hello
</h1>
```

You can find all about jade at [jade-lang.com](http://jade-lang.com/) or convert html to jade at [html2jade.org](http://html2jade.org/).

In the block scroll to the button and you will find:

```jade
#addFilter.ui.green.down.large.button
  i.add.sign.icon
  | Add Filter
```

This is the green large button with the add sign and the description "Add Filter" in the bottom of the right "Filter" menu. This project uses [Semantic.ui](http://semantic-ui.com/elements/button.html) as CSS Framework to keep the code readable. 

Now we want to add a new blue button with a paint brush icon and the description "Apply Depth Color". To access the button later you have to add an id like ```#applyDepthColor``` the complete [icon set](http://semantic-ui.com/elements/icon.html) can also be found on semantic-ui.com.

Add the code below the green button, but pay attention to the indentations.

```jade
#addFilter.ui.green.down.large.button
  i.add.sign.icon
  | Add Filter
#applyDepthColor.ui.blue.down.large.button
  i.paint.brush.icon
  | Apply Depth Color
```

That's it. If you refresh your page you will see the new button.

Now we need to add the click function. Therefore you need to scroll up in the file and goto the block "scripts" somewhere in the ```$( document ).ready(function() { ... }``` you can place the following code:

```javascript
$('#applyDepthColor').click(function() {
    $.post( "/get/depth", function( paths ) {
          
    });
});
```

This will add the defined function to the button click listener. In this function we're using jquery.post to generate an ajax request to call our new server function at ```/get/depth``` the response is used as input for the callback function and holds the path_ids and it's depths as an array. Now we want to apply the color to all paths visible in this frame.

```javascript
$('#applyDepthColor').click(function() {
    $.post( "/get/depth", function( paths ) {
        longestPath = Math.max.apply(Math, paths.map(function(path){return path.length;}))
        paths.forEach(function(path) {
           color = "#0000"+Math.round((path.length/longestPath)*255).toString(16);
           tracking.colorizePath(path.path_id, color); 
        });
    });
});
```

This will call the colorizePath function in the tracking module with the parameters path_id and a color value between ```#000000 // black``` and ```#0000ff // blue``` depends on the relative path length. 

You will noticed if you click on the button, that the tracking.colorizePath function does not exists - for now.
But you can add it simply by open the file ```tracking.js``` located in ```./public/js/```.

This is an object oriented JavaScript module. Yes - it is possible to do some OOP with JavaScript. If you are not familiar with OOP in JavaScript you can read the (tutorial on developer.mozilla.org)[https://developer.mozilla.org/de/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript] and come back later. 

All functions beginning with ```this.``` are public. So we need to add a new function near by the other ```this.``` functions in the file like:

```javascript
this.colorizePath = function(id, color) {

}
```

Now the code run without an error, but we need to fill the function with some functionality. We don't have to create everything new look at the existing functions and try to reuse them.

```javascript
this.colorizePath = function(id, color) {
    var predecessors = getAllPredecessors(id);
    var pathCells = [];
    
    $.each(predecessors, function(key, predecessor) {
        var completeTree = getFutureCells(getCachedPath(predecessor), self.getFrameId());
        pathCells = pathCells.concat(completeTree);
    });

    $.each(pathCells.unique(), function(key, cell) {
        selectedCells.push(cell);
        selectedCellsColor.push([cell, color]);
        drawMask(cell);
    })
}
```

This function is very similar to the ```this.selectPath``` function. But it does not need to handle a click to get the path because it expects a path in it's parameters and it use a color parameter to color the cells and not the selectionColor variable.

That's it we are finished with the implementation of our new feature.

### Last but not least

- Push your local changes to your GitHub repository

    ```bash
git add --all 
git commit -m "add my new feature"
git push
```

- Create a pull request

  Login to your github account and go to the repository. Click on the green "New pull request" button and create a pull request, so that your feature can be merged into the main repository.