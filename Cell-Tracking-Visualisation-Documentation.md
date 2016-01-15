## Start using the tool

Cell-Tracking-Visualisation is a web interface that allows to select and highlight cells (and a complete cell family tree) in a video.

The main menu consists of links to "Home", "Upload" and "Experiments" pages.

- Home

  This page contains information and a link to the github repository. 

- Upload 

  The upload page provides a form to create a new experiment.
  Experiment name and a zip file (contains labeled data) are required otherwise description and authors are possible fields.

  Read more about the labeled data format.

- Experiments

  Here you can find previews and links to all existing experiments.

- Experiment page

  The Experiment page shows the image data as video and preload the cell family trees in the background.
  It's possible to click at the video to select cells. After a mitosis both parent and child cell will be selected.
  
  The toolbox at the right side allows the user to select contrast variations, the selection color (to select cells in different colors) and the selection mode (single cell and complete family).

## Development guide

The developer documentation guide describes the file structure, json input formats and the express routes.

 