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

To collect all trees, you need to expand the REST-API to a function which expects a array of cell ids and returns the depth of its tree.

So you have to open the ./routes/experiment.js file which contains all functions associated with the experiment view. Scroll down the line 

```javascript 
module.exports = router;
```

and add a new function above.

```javascript 
router.post('/get/depth', function(req, res) {
	
});
```

This empty function is now bond to /experiments/get/depth ```(Method == POST)```  and it's parameters are the incoming **req**uest and it's **res**ponse
