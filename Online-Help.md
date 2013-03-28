**NOTE: This page is a work in progress. I'll remove this label when all options have been documented.**

<a href="#print_settings_tab_label">Print Settings</a>
<ul>
<li><a href="#transform_section_label">Transform</a></li>
<li><a href="#accuracy_section_label">Accuracy</a></li>
<li><a href="#skirt_section_label">Skirt</a></li>
<li><a href="#support_material_section_label">Support</a></li> 
<li><a href="#print_settings_section_label">Print Settings</a></li>
<li><a href="#retraction_section_label">Retraction</a></li>
</ul>  
 
<a href="#printer_and_filament">Printer and Filament</a>
<ul>
<li><a href="#printer_section_label">Printer</a></li>
<li><a href="#filament_section_label">Filament</a></li>
<li><a href="#prind_speed_section_label">Print Speed</a></li>
<li><a href="#other_speed_settings_section_label">Other Speed Settings</a></li>
</ul>  
<a href="#start_end_gcode">Start/End GCODE</a>  
<a href="#advanced">Advanced</a>  




<a id="print_settings_tab_label"/>
# Print Settings  

## <a id="transform_section_label"/>Transform  

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="scale_label"/><strong>Scale</strong></td>
      <td><a id="scale_description"/>Decides whether Slic3r will scale up/down the model</td>
      <td><a id="scale_example"/>1.2 will scale the object to 120% of the original size</td>
      <td><a id="scale_default"/>1 (100%)</td>
    </tr>
    <tr>
      <td><a id="rotate_label"/><strong>Rotate</strong></td>
      <td><a id="rotate_description"/>Rotates the model around the Z (vertical) axis</td>
      <td><a id="rotate_example"/>180 will turn the object 180 degrees (turn it around)</td>
      <td><a id="rotate_default"/>0</td>
    </tr>
    <tr>
      <td><a id="duplicate_x_label"/><strong>Copies along X</strong></td>
      <td><a id="duplicate_x_description"/>Creates additional copies along X axis</td>
      <td><a id="duplicate_x_example"/>Using "3" will produce 3 copies of the object on the X axis</td>
      <td><a id="duplicate_x_default"/>1</td>
    </tr>
    <tr>
      <td><a id="duplicate_y_label"/><strong>Copies along Y</strong></td>
      <td><a id="duplicate_y_description"/>Creates additional copies along Y axis</td>
      <td><a id="duplicate_y_example"/>Using "3" will produce 3 copies of the object on the Y axis</td>
      <td><a id="duplicate_y_default"/>1</td>
    </tr>
    <tr>
      <td><a id="duplicate_distance_label"/><strong>Distance between copies</strong></td>
      <td><a id="duplicate_distance_description"/>How much space (in mm) will be between copies</td>
      <td><a id="duplicate_distance_example"/>Using "20" will space the objects 20mm apart (from the edge of each object)</td>
      <td><a id="duplicate_distance_"/>6</td>
    </tr>
</table>  
## <a id="accuracy_section_label"/>Accuracy

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="layer_height_label"/><strong>Layer height (mm)</strong></td>
      <td><a id="layer_height_description"/>Defines the height of every layer</td>
      <td><a id="layer_height_example"/>An object that is 5mm high and printed at 0.5mm layer height will be printed in 10 layers. With every layer 0.5mm high</td>
      <td><a id="layer_height_default"/>0.4 (mm)</td>
    </tr>
    <tr>
      <td><a id="first_layer_height_ratio_label"/><strong>First Layer Height Ratio</strong></td>
      <td><a id="first_layer_height_ratio_description"/>This defines the ratio (percentage) at which the first layer will be printed</td>
      <td><a id="first_layer_height_ratio_example"/>A ratio of 0.75 with layer height set at 0.4mm would mean a first layer printed at 0.3mm</td>
      <td><a id="first_layer_height_ratio_default"/>1 (100%)</td>
    </tr>
    <tr>
      <td><a id="infill_every_n_layers_label"/><strong>Infill Every N Layers</strong></td>
      <td><a id="infill_every_n_layers_description"/>Define how often to infill, rather than every layer</td>
      <td><a id="infill_every_n_layers_example"/>2 would infill on every other layer</td>
      <td><a id="infill_every_n_layers_default"/>1</td>
</table>  

## <a id="skirt_section_label"/>Skirt and Brim

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="loops_label"/><strong>Loops</strong></td>
      <td><a id="loops_description"/>Defines the number of loops to print surrounding the object to print</td>
      <td><a id="loops_example"/>2 loops would mean that before printing the object, the printer will print 2 complete loops around the object to be printed</td>
      <td><a id="loops_default"/>1</td>
    </tr>
    <tr>
      <td><a id="distance_from_object_label"/><strong>Distance From Object (mm)</strong></td>
      <td><a id="distance_from_object_description"/>The amount of distance between the loops and the object that will be printed</td>
      <td><a id="distance_from_object_example"/>10 would mean that the loops will be printed 10mm (1cm) away from the object</td>
      <td><a id="first_layer_height_ratio_default"/>6 (mm)</td>
    </tr>
    <tr>
      <td><a id="skirt_height_label"/><strong>Skirt Height (Layers)</strong></td>
      <td><a id="skirt_height_description"/>The amount of layers that the skirt will be printed for</td>
      <td><a id="skirt_height_example"/>5 would mean the skirt is printed for the first 5 layers of the object</td>
      <td><a id="skirt_height_default"/>1</td>
</table>  

## <a id="support_material_section_label"/>Support Material 

<table> 
    <tr> 
      <td><em>Option</ed></td>
      <td><em>Description</ed></td>
      <td><em>Example</ed></td>
      <td><em>Default</ed></td>
    </tr> 
    <tr> 
     <td><a id="Overhang_threshold_label"/><strong>Overhang theshold</strong></td>
      <td><a id="overhang_threshold_description"/>Threshold for overhangs in degrees</td>
      <td><a id="overhang_threshold_example"/>45 is reasonable for most prints </td>
      <td><a id="perimeters_default"/>45</td>
    </tr>
    <tr>
      <td><a id="pattern_label"/><strong>Pattern</strong></td> 
      <td><a id="pattern_description"/>Selects the support material pattern</td> 
      <td><a id="pattern_example"/>Rectilinear is a very common choice</td> 
      <td><a id="pattern_default"/>Rectilinear</td>
    </tr>  
    <tr> 
      <td><a id="pattern_spacing_label"/><strong>Pattern Spacing</strong></td> 
      <td><a id="pattern_spacing_description"/>Selects the spacing between instances of the pattern in mm</td> 
      <td><a id="pattern_spacing_example"/>2.5 mm should produce standard infill</td> 
      <td><a id="pattern_spacing_default"/>2.5mm</td> 
    </tr> 
    <tr> 
      <td><a id="pattern_angle_label"/><strong>Pattern Angle</strong></td> 
      <td><a id="pattern_angle_description"/>Angle at which the pattern is drawn</td> 
      <td><a id="pattern_angle_example"/> Typically this setting is left at 0 degrees </td> 
      <td><a id="pattern_angle_default"/> 0 </td> 
    </tr> 
</table>

## <a id="print_settings_section_label"/>Print Settings

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="perimeters_label"/><strong>Perimeters</strong></td>
      <td><a id="perimeters_description"/>The number of outlines on an object for every layer</td>
      <td><a id="perimeters_example"/>2 will draw 2 solid outlines around the edge of the object</td>
      <td><a id="perimeters_default"/>3</td>
    </tr>
    <tr>
      <td><a id="solid_layers_label"/><strong>Solid Layers</strong></td>
      <td><a id="solid_layers_description"/>The amount of layers that will be completely filled (top and bottom of object)</td>
      <td><a id="solid_layers_example"/>5 will produce 5 solid layers on the top and 5 layers on the bottom of the object</td>
      <td><a id="solid_layers_default"/>3</td>
    </tr>
    <tr>
      <td><a id="fill_density_label"/><strong>Fill Density</strong></td>
      <td><a id="fill_density_description"/>Is the amount of infill to be used when filling the internal space in your object</td>
      <td><a id="fill_density_example"/>0.5 will fill 50% off the layer with plastic</td>
      <td><a id="fill_density_default"/>0.4 (40%)</td>
    </tr>
    <tr>
      <td><a id="fill_angle_label"/><strong>Fill angle (°)</strong></td>
      <td><a id="fill_angle_description"/>The angle at which the infill will be put on the layers</td>
      <td><a id="fill_angle_example"/>45 degrees will start to draw the infill at a 45 degree angle between Y and X axis</td>
      <td><a id="fill_angle_default"/>45°</td>
    </tr>
    <tr>
      <td><a id="fill_pattern_label"/><strong>Fill Pattern</strong></td>
      <td><a id="fill_pattern_description"/>The algorithm used to calculate the infill pattern</td>
      <td><a id="fill_pattern_example"/></td>
      <td><a id="fill_pattern_default"/>rectilinear</td>
    </tr>
    <tr>
      <td><a id="solid_fill_pattern_label"/><strong>Solid Fill Pattern</strong></td>
      <td><a id="solid_fill_pattern_description"/></td>
      <td><a id="solid_fill_pattern_example"/></td>
      <td><a id="solid_fill_pattern_default"/>rectilinear</td>
    </tr>

</table>  

## <a id="retraction_section_label"/>Retraction

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="length_label"/><strong>Length (mm)</strong></td>
      <td><a id="perimeters_description"/>The amount of filament to be retracted before repositioning</td>
      <td><a id="perimeters_example"/>1 will retract 1mm of filament every time the extruder travels </td>
      <td><a id="perimeters_default"/>1 (mm)</td>
    </tr>
    <tr>
      <td><a id="lift_z_label"/><strong>Lift Z (mm)</strong></td>
      <td><a id="lift_z_description"/>The distance the Z-axis will move up before it moves to a new point of extrusion</td>
      <td><a id="lift_z_example"/>5 will move the Z-axis up 5mm every time the extruder moves to a new point of extrusion</td>
      <td><a id="lift_z_default"/>0 (mm)</td>
    </tr>
    <tr>
      <td><a id="speed_label"/><strong>Speed (mm/s)</strong></td>
      <td><a id="speed_description"/>The speed at which the Z-axis moves up and down</td>
      <td><a id="speed_example"/>30 will move the Z-axis up and down at 30mm per second</td>
      <td><a id="speed_default"/>30 (mm/s)</td>
    </tr>
    <tr>
      <td><a id="extra_length_on_restart_label"/><strong>Extra Length On Restart</strong></td>
      <td><a id="extra_length_on_restart_description"/>Extrude this amount extra when restarting after a retract</td>
      <td><a id="extra_length_on_restart_example"/>1 would add 1mm of extrusion. A 2mm retract would then be followed by a 3mm extrusion</td>
      <td><a id="extra_length_on_restart_default"/>0</td>
    </tr>
    <tr>
      <td><a id="minimum_travel_after_retraction_label"/><strong>Minimum Travel After Retraction (mm)</strong></td>
      <td><a id="minimum_travel_after_retraction_description"/>The minimum amount for the extruder to travel before it reverses filament</td>
      <td><a id="minimum_travel_after_retraction_example"/>2 means that the extruder will only revers filament after repositioning further then 2mm</td>
      <td><a id="minimum_travel_after_retraction_default"/>2 (mm)</td>
    </tr>
</table>  

<a id="printer_and_filament"/>
# Printer and Filament  

## <a id="printer_section_label"/>Printer

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="nozzle_diameter_label"/><strong>Nozzle Diameter</strong></td>
      <td><a id="nozzle_diameter_description"/>The diameter of the nozzle you use</td>
      <td><a id="nozzle_diameter_example"/>0.5 means that your nozzle has a 0.5mm hole in it where the plastic is extruded from</td>
      <td><a id="nozzle_diameter_default"/>0.5 (mm)</td>
    </tr>
    <tr>
      <td><a id="printer_center_label"/><strong>Printer Center</strong></td>
      <td><a id="printer_center_description"/>The center of the X-axis and Y-axis</td>
      <td><a id="printer_center_example"/>X: 100 and Y: 100 means that the center of your printbed is located at 100mm in the X-direction and 100mm in the Y-direction</td>
      <td><a id="printer_center_default"/>X: 100, Y:100 (mm)</td>
    </tr>
    <tr>
      <td><a id="use_relative_e_distances_label"/><strong>Use Relative E Distances</strong></td>
      <td><a id="use_relative_e_distances_description"/>Specify extruder movements relative to the previous position, rather than in absolute terms</td>
      <td><a id="use_relative_e_distances_example"/></td>
      <td><a id="use_relative_e_distances_default"/>Unchecked</td>
    </tr>
    <tr>
      <td><a id="extrusion_axis_label"/><strong>Extrusion Axis</strong></td>
      <td><a id="extrusion_axis_description"/>The name of the axis (motor) that is used to extrude from</td>
      <td><a id="extrusion_axis_example"/>E means that the axis you use to extrude from is defined as the letter "E"</td>
      <td><a id="extrusion_axis_default"/>E</td>
    </tr>
    <tr>
      <td><a id="z_offset_label"/><strong>Z Offset</strong></td>
      <td><a id="z_offset_description"/>Amount to add to all Z axis coordinates</td>
      <td><a id="z_offset_example"/>1 would shift your entire print up 1mm</td>
      <td><a id="z_offset_default"/>0</td>
    </tr>
</table>  

## <a id="printer_section_label"/>Filament

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="diameter_label"/><strong>Diameter (mm)</strong></td>
      <td><a id="diameter_description"/>The diameter of the filament used (generally 1.75 or 3mm)</td>
      <td><a id="diameter_example"/>3 means that your filament has a diameter of 3mm</td>
      <td><a id="diameter_default"/>3 (mm)</td>
    </tr>
    <tr>
      <td><a id="extrusion_multiplier_label"/><strong>Extrusion Multiplier</strong></td>
      <td><a id="extrusion_multiplier_description"/>You can use this to compensate for the diameter of the filament</td>
      <td><a id="extrusion_multiplier_example"/>1.2 would mean that your filament diameter is 120% of the "Filament Diameter" option (3mm x 1.2 = 3.6mm) </td>
      <td><a id="extrusion_multiplier_default"/>1 (100%)</td>
    </tr>
    <tr>
      <td><a id="temperature_label"/><strong>Temperature (°C)</strong></td>
      <td><a id="temperature_description"/>The hot-end temperature to print with (generally 185°C for PLA and 230°C for ABS)</td>
      <td><a id="temperature_example"/>200 would mean that your hotend will be heated to 200°C before and during printing</td>
      <td><a id="temperature_default"/>200 (°C)</td>
    </tr>
</table>  

## <a id="printer_section_label"/>Print Speed

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="perimeters_label"/><strong>Perimeters (mm/s)</strong></td>
      <td><a id="perimeters_description"/>The speed at which the outer shell of the object will be printed at</td>
      <td><a id="perimeters_example"/>30 means that outlines of an object will be printed at 30mm per second</td>
      <td><a id="perimeters_default"/>30 (mm/s)</td>
    </tr>
    <tr>
      <td><a id="small_perimeters_label"/><strong>Small Perimeters (mm/s)</strong></td>
      <td><a id="small_perimeters_description"/>The speed at which the perimeters of inner gaps or holes will be printed at</td>
      <td><a id="small_perimeters_example"/>30 means that inner perimeters will be printed at 30mm per second</td>
      <td><a id="small_perimeters_default"/>30 (mm/s)</td>
    </tr>
    <tr>
      <td><a id="infill_label"/><strong>Infill (mm/s)</strong></td>
      <td><a id="infill_description"/>The speed for filling objects</td>
      <td><a id="infill_example"/>60 means that infill will be printed at 60mm per second</td>
      <td><a id="infill_default"/>60 (mm/s)</td>
    </tr>
    <tr>
      <td><a id="solid_infill_label"/><strong>Solid Infill (mm/s)</strong></td>
      <td><a id="solid_infill_description"/>The speed for filling layers that are completely solid, like the first and last few layers of a print</td>
      <td><a id="solid_infill_example"/>60 means that solid infill will be printed at 60mm per second</td>
      <td><a id="solid_infill_default"/>60 (mm/s)</td>
    </tr>
    <tr>
      <td><a id="bridges_label"/><strong>Bridges (mm/s)</strong></td>
      <td><a id="bridges_description"/>The speed for printing bridges (sectors in a print that are not directly printed on underlaying layers</td>
      <td><a id="bridges_example"/>60 means that bridges will be printed at 60mm per second</td>
      <td><a id="bridges_default"/>60 (mm/s)</td>
    </tr>
</table>  

## <a id="printer_section_label"/>Other Speed Settings

<table>  
    <tr>
      <td><em>Option</em></td>
      <td><em>Description</em></td>
      <td><em>Example</em></td>
      <td><em>Default</em></td>
    </tr>
    <tr>
      <td><a id="travel_label"/><strong>Travel (mm/s)</strong></td>
      <td><a id="travel_description"/>The speed at which the axes move when they are not laying down plastic</td>
      <td><a id="travel_example"/>130 means that the axes will move at 130mm per second when the printer is travelling</td>
      <td><a id="travel_default"/>130 (mm/s)</td>
    </tr>
    <tr>
      <td><a id="bottom_layer_speed_ratio_label"/><strong>Bottom Layer Speed Ratio</strong></td>
      <td><a id="small_perimeters_description"/>The ratio at which the first layer will be printed</td>
      <td><a id="small_perimeters_example"/>0.3 means that the first layer will be printed at 30% in comparison to the other layers</td>
      <td><a id="small_perimeters_default"/>0.3 (30%)</td>
    </tr>
</table>


<a id="start_end_gcode"/>
# Start/End GCODE  
## <a id="gcode_section_label"/>G-code
<p id="gcode_text">
  G-code is a set of instructions used by the printers firmware to interpret motor movements.
  Slic3r transforms a 3D object into G-code. When printing the code is sent to the printer.
</p> <p>
  Slic3r supports variable substitution in G-Code.  Any text in the form of [variable_name] will be substituted with the variable's value.
</p> <p>
  Example: If first_layer_temperature was set to 185c,
</p> <p>
    M109 S[first_layer_temperature] ; Wait for the extruder to reach temperature
</p> <p>
  Would be changed to:
</p> <p>
    M109 S185 ; Wait for the extruder to reach temperature
</p> <p>
  For more information about G-code go to: <a href="http://www.reprap.org/wiki/G-code">http://www.reprap.org/wiki/G-code</a>
</p>

## <a id="start_gcode_section_label"/>Start G-code
<p id="start_gcode_text">
  Start G-code is the code that will be executed before the actual print starts.
  This code can do a variety of things, like home all axes, heat up the extruder and heated bed, ...
  The default start G-code in slic3r is:
  <ul>
    <li>G28 ; home all axes</li>
  </ul>
</p>

## <a id="end_gcode_section_label"/>End G-code
<p id="end_gcode_text">
  End G-code is the code that will be executed the printing is done.
  This code can do a variety of things, like home all axes, turn off the extruder and heated bed, turn off the motors, ...
  The default end G-code in slic3r is:
  <ul>
    <li>M104 S0 ; turn off temperature</li>
    <li>G28 X0  ; home X axis</li>
    <li>M84     ; disable motors</li>
  </ul>
</p>

<a id="advanced"/>
# Advanced  
