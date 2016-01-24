## Start using the tool

Cell-Tracking-Visualisation is a web interface that allows to select and highlight cells (and a complete cell family tree) in a video.

The main menu consists of links to "Home", "Upload" and "Experiments" pages.

<img src="https://cloud.githubusercontent.com/assets/1525818/12359994/88c155c6-bbb5-11e5-87d0-35ef9e7ab9d7.png">

**Home**

  This page contains information and a link to the github repository. 

**Upload** 

  The upload page provides a form to create a new experiment.
  Experiment name and a zip file (contains labeled data) are required otherwise description and authors are possible fields.

  Read more about the labeled data format.

**Experiments**

  Here you can find previews and links to all existing experiments.

**Experiment page**

  The Experiment page shows the image data as video and preload the cell family trees in the background.
  It's possible to click at the video to select cells. After a mitosis both parent and child cell will be selected.

<img src="https://cloud.githubusercontent.com/assets/1525818/12359997/8b051f48-bbb5-11e5-802a-bb45098b6a88.png" width="380">
  
  The toolbox at the right side allows the user to select contrast variations, the selection color (to select cells in different colors) and the selection mode (single cell and complete family).

<img src="https://cloud.githubusercontent.com/assets/1525818/12359991/84663488-bbb5-11e5-9280-433311d0d12b.png" max-width="480">
  
## Development guide

The [[developer documentation|Development-Guide]] guide describes the [[file structure|JSON-data-structure]], json input formats and the express routes.

 