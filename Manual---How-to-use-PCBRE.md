This needs further work to tidy up and make readable but is currently a dump of transcripts with david carne:

## Rotating Components
With regards to rotating components; you can use the "theta" field in the component editor. You can also use the shift-click placement mode for components.

## Colors of Layer Traces
For colors of layer traces; just open the edit stackup dialog and double click the color box.

## Load a saved pcbre project
In terminal run: pcbre name_of_save

## Vias
Go to the stackup dialog, right click, add a viapair (need at least two layers)
long-click on the Via icon, then select the created viapair
Click on the window to add vias


## Cancel traces/airwires and components
Use the s button to select

## Cycle Image 
This is to cycle through image order ie ie if you have more than 1 image per PCB layer (For example, lets say you took a bunch of pics with the parts all on and a scan with parts removed but all are All of the pictures correspond to the "top layer"). Because PCBRE can re-project perspctive images - I'm sure you've used that bit), cycle image order changes the order that those are drawn, in case they overlap. Its great for when you don't want to depopulate a board, and some of the angles of photograph have tall components obstructing the board.

## Keypoint Alignment:
once you have one piece of imagery (imported via RectAlign)
you then can align something else to it via Keypoints
Basically, go to the "aligned" tab in the keypoint align window
add keypoints, drag them to where they should be in world space
(you'll want to hide the layer you're adding while doing so)
then go back to the unaligned tab, and move those keypoints to where they should be on the unaligned image
you'll need to check the 'use' checkbox to get them to show up in that tab
so, after doing that, you should have at least 4 keypoints in that dropdown menu
Then when you click save, and associate imagery with a layer, it should work

## Airwires

For example, where you've measured a connection, but don't know where it is physically, IE - where you have a multilayer board that you haven't delayered. or where you haven't desoldered all the components and can't see under some

##  Image import section:
visiable layers section is because if you already have like 12-16 images loaded you might want to view specific ones when doing the alignment because only certain layers may have common features So, its just for showing/hiding images while setting up the alignment.

Either load a scan (with known X/Y DPI) or just use a photograph and use the "rect alignment" mode which basically takes a rectangular feature and its real world dimensionsthen calculates the angle / FoV that the image was acquired with. so the image is loaded in planar spac then after that, you use keypoint alignment to align additional images. This is where you identify common points on multiple images whether its from the same side of the board or say vias that go through the board then PCBRE solves for the transform matrix needed to bring the new image into "world space" Basically, everything is done in "world space" which has real dimensions / etc. 

the process of image loading is intended to correctly map images to that world space

## Automatic cleanup - not used yet as code has to be implemented