## How to
* Open "OHM64.xml" inside of Resolume Avenue/Arena via `preferences > midi > load …` This is just a sample to get you started. You can remap the buttons to your likes. Although there are some specific buttons which are hard-coded for now. I'll implement some basic MIDI mapping feature sooner or later.
* Then set Resolume to listen to OSC on port 7000 and send on 7001. Also set a MIDI channel to listen to for incoming messages. This channel we will set in OHM2Resolume later. Close Resolume.
* Now connect the Ohm64 to your machine and open either **OHM2Resolume x.xx.maxpat** or **MAIN.maxpat** (Development versions).
* Set the MIDI channel in the drop-down list "Midi out" that Resolume listens to.
* Press button "read" to import the Resolume composition of your choice. After a few seconds, depending on the size of your comp, the buttons in the patch and on your Ohm64 should light up.
* Next start Resolume again and you should be good to go wild.
*If the patch can't find your controller, try button select manually.

## Mapping map

This map shows an overview of all the mapping. The "toggle button" and "shift button" are in the lower right area and change the behavior of the other elements.

![MApping map overview](http://tschoepler.net/wp-content/uploads/2011/05/Mapping-Map-new.jpg)

## Example Videos

###Documentation Part 1
http://vimeo.com/14839891

###Documentation Part 2
http://vimeo.com/14857846