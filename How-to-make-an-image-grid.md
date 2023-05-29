## What is image grid?
Grid is an image, composed of multiple images. You can add text overlays with information about each picture like its seed, prompt etc. It's a great way to compare different parameters.

![testbed imagemagick1 0](https://github.com/stassius/StableHoudini/assets/35260274/2df702f2-9cc7-4a75-a8d3-511d57b787b0)

## How to make a grid in Stable Houdini?

First you need to download and install ImageMagick, a free image-editing library: https://imagemagick.org/script/download.php

Append your network with a WaitForAll node. It will wait for all the tasks to complete and gather them into one task. After it put an ImageMagick node. Set the output directory and cook the node, you'll get a simple grid of all your incoming images.

![image](https://github.com/stassius/StableHoudini/assets/35260274/167490b5-74b0-441e-8b34-84b79f41eefd)

## How to add text overlay
If you want to add text overlay, append an SD Png Info node before the WaitForAll node. It will create attributes for all the generation parameters. 
In the WaitForAll node change Apply operation to "Append to array".

![image](https://github.com/stassius/StableHoudini/assets/35260274/99b52319-e716-4e22-ac00-1a7bea86179c)


In the ImageMagick node select:

Overlay: Attribute array

Attribute array name: any attribute, for example `seed`.

Extra arguments (Custom Value):

`fill` - `white` (font color)

`pointsize` - `40` (font size).

![image](https://github.com/stassius/StableHoudini/assets/35260274/c0e8dc7f-404e-4a24-9b9e-598ae6b939e6)


Cook node and you'll get captions under each image.

Note that you need to manually delete the resulting image before recook. Right-click on the node, choose "Delete this node's output files...".

![image](https://github.com/stassius/StableHoudini/assets/35260274/43cba0d3-9a73-4622-bda8-6d4fd719607b)

You can add more Extra arguments for more precise control over the result, see the ImageMagick documentation.