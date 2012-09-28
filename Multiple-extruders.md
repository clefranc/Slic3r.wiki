If you have a dual (or even more than two) extruder setup, Slic3r can be used in two ways:

* you can print a normal single-material object by assigning different features to different extruders: for example perimeter/infill/support material;
* you can print a multi-material object by assigning each material to an extruder

## First step: configure your extruders

Open the _Printer Settings_ tab, then open the _General_ section and look under _Capabilities_. Set the _Extruders_ option to the number of extruders your machine has.

Then open the _Extruder 1_ section on the left and configure the nozzle diameter. Go on with _Extruder 2_: this time you may want to configure the offset too. This should contain the positive distance from the first extruder's position (this is why you leave this at 0,0 for the first one). If your firmware knows about the extruders' offsets and takes them into account automatically, leave every offset at 0,0 in Slic3r.

## Second step: assign filaments and temperatures to extruders

Open the Plater tab. You'll notice two (or more) dropdown menus near _Filament_, in the center. You can assign filament presets to each extruder there.

## Printing a single-material object with multiple extruders

Just load one or more single-material objects in the plater and then open the _Print Settings_ tab. Then go to the _Multiple Extruders_ section and assign features to extruders.

## Print a multi-material object

Just load your (AMF) multi-material object and export G-code as usual. The first object material will be assigned to the first extruder, the second one will be assigned to the second extruder and so on. Future versions of Slic3r will probably contain facilities to manage this mapping more powerfully.

## How to make a multi-material file

If your CAD program is not able to export a multi-material AMF file, Slic3r provides a convenient way to merge multiple STL files, representing material regions of the same object, to a single AMF file. The STL files must share the same coordinates and origin, of course. This feature is easily accessed by using the _Combine multiple STL files..._ item from the _File_ menu item.

...now share pictures of your multi-material prints! ;-)
