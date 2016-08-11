# Contents
* [Upper/Lower Hexagon](#upperlower-hexagon)
* [Slides](#slides)
* [Installing the Effector](#effector)
* [Electronics](#electronics)
    * [Endstops](#endstops)
* [Extruder](#extruder)
* [Printbed](#printbed)

***

# Assembly Notes
## Suggestions

* Because the shelf tracks vary in thickness, test-fit each slide on each track. Pick the best three fits and use those for the travel tracks. This will save time on filing later.

## Upper/Lower Hexagon

1. Assemble the pulleys and upper vertices.
    1. Install the bearings into the pulleys. I used a mallet to hammer the first bearing in and get it started, and then inserted a short M5 bolt through both and continued to mallet until flush.
![pulleys](http://i.imgur.com/TVi6LmS.jpg) 
    1. Thread a long bolt through the front and slide the pulley on. You do not want to have the bolt sticking into the back channel, but it can rest. You may need to shim and/or use some jam nuts (pictured are tslot preassembly nuts) to fix the bolt's position if it's a loose fit in the hole.
![finished assembly](http://i.imgur.com/hDr5iUA.jpg)
1. Ream out the 5mm holes on the [side pieces](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/attach-points.stl) with a 7/16" (5.6mm) drill.
    * A M5 screw should slide easily into the holes.
    * Do not ream the corresponding holes on the [vertices](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/vertex.stl); these should print tightly enough to allow the screw to tap them.
1. Install a M5 nut into the vertex as shown: ![M5 nut installed](http://imgur.com/nPp9sP4.jpg)
1. Use 24 M5x20 bolts to fix the sides to the bottom vertices as shown in the picture: ![Assembled pieces](http://i.imgur.com/Ax0nAkV.jpg?1)
    * You can use more bolts if desired, but 4-6 per side should be sufficient.
    * If there is a loose fit on the vertex holes or they are stripped, add M5 nuts.
1. Affix the assembled lower section onto a solid plank of MDF or plywood with 36 wood screws.
1. Slide the drive pulley onto drive shaft, do not tighten. Orient the flat of the motor shaft so that it is facing up.
    * If using string, slide the spool onto the drive shaft instead.
1. Install the motor with 2 M3 screws. and the short arm of a M3 hex key. You can use 2 more if desired, but it is difficult to reach these two screws. ![belt,motor](http://i.imgur.com/JpNEVKj.jpg?1)
1. Dry-fit the bed to check for clearance, and secure the pulley appropriately so that the belt has room to travel.

1. Place one of the regular shims in the lower-most slot of the shelving track and insert that end into one of the vertices. 
    * It is helpful to use a mallet and to install the end of the track that has a tighter fit into the bottom section.
1. Use a M5x20 screw to hold the shim in place after installation.
1. Repeat above two steps until all 5 are installed.
1. Place the upper section onto the track sections, slide shims into place. ![upper section](http://i.imgur.com/FSU9HM0.jpg)
    * The three long shim pieces go into the pulley vertices. 
1. Apply mallet until the holes line up on all five, and fasten into place with M5x20 screws. 

## Slides

1. Test-fit all of the slide pieces to make sure they move cleanly. You may need to use a file to make this work out for you. ![slide](http://i.imgur.com/ppdJK0S.jpg)
1. Half-assemble one of the cars around a rail.
1. Finish assembly.
1. Carefully thread belt around pulley and down to the car. You want this to be as tight as you can get.
    * Any slack here will generally translate into backlash, which complicates (read: makes inaccurate) all of the probing.
1. Fold the belt around onto itself and secure with 2-3 zipties. 
    * Make sure one of the zipties is as close to the anchor as you can manage.
    * Alternate the position of the "buckle" from the first to the second tie to get it as close to possible as the first.
    * The third tie should go further up. 

## Effector

1. Assemble the rods with the ends and secure all 6 onto the effector body.
1. Secure the other end of each rod, in turn to the carriages. ![assembled](http://i.imgur.com/qc3VW8z.jpg)

![belt,pulley](http://i.imgur.com/JlswAjm.jpg?1)

## Endstops

Each endstop should bolt with M2.5 screws to the "long" shims. You may need to widen the holes with a small hand drill (pin vise). 

## Printbed 

1. Align the heatbed surface with the holes and use 3 wood screws to secure it to the
1. Ream/drill out the other three holes with a slightly smaller than M3 drill bit and install the retention clips for the glass bed.
    * If no glass is being used, omit this step.
    * You may use #6-32x5/8" machine screws instead, these will self-tap into the aluminum bed and seem to 
      provide better grip.

## Extruder
1. Use 4 small zipties to create small loops around the 4 holes on the back of the extruder body.
1. Use 4 larger zipties to bind the extruder body about 40-50% up the length of the machine to one of the support towers as pictured. 
    * Aim to thread the larger ties through the bottom of one of the slots and the top of another, such that tightening the large ties will hold the extruder stable. 
![mounted extruder](http://i.imgur.com/ztaQAz7.jpg)
1. Install hobbed gear onto motor shaft.
1. Install motor into extruder body.
1. Assemble and install idler. 
1. Install the PTC (push-to-connect) fitting into the [ptc groovemount adapter](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/ptc.stl). 
1. Use 2 M5x20 bolts to attach the ptc groovemount adapter
1. Below the extruder body, install the spool holder. The tabs should line up with the shelving track, 
   and the "tab" at the far end of the holder should be facing up.

## Electronics

1. Connect the endstops and motors in the following order: X->Y->Z, counter-clockwise.
    * It helps to label the tower/cars/cables with a permanent marker to keep things straight. 
    * It is critical that the endstop and motor connected to an axis are indeed on that axis, 
      or else you will (probably) break something!

## Initial setup
1. Test-fit the slides repeatedly during assembly, use generous amounts of lubricating spray. 
    * Too loose is as bad as too tight. 
    * Too tight and the belt will slip on the pulley, too lose and lash is introduced into the system.
1. If using Smoothieboard or compatible electronics (or something else similarly advanced):
    1. Install the [probe](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/jhead_probe.stl) onto the effector (in place of the hotend). Connect it to the appropriate place on the board.
        * Use the XMin endstop position for the probe if the [provided configuration](https://github.com/lordofhyphens/hexydelta-solid/blob/master/configs/smoothieware.smoothieboard.config) is used.
        * Use or resize the probe to approximate your hotend's length. 
            * The jhead probe was sized for a [J-Head Mk V-BV](https://www.hotends.com/index.php?route=product/product&product_id=88).
            * E3D clones can probably use the E3D probe. 
    1. Configure delta-calibration and delta-grid.
    1. Make sure that gamma_max is set appropriately. It is better to have it be too short than too long.
    1. Run G32.
        * Watch for any warnings and test the fit of the slides if you run into problems.
        * If the probe switching to its slow movement too early, increase gamma_max.
    1. Save the configuration with M500.
    1. Run G31.
    1. Save the grid with M374
    1. Remove the probe.
    1. Install hotend.
    1. Run G28.
    1. Slowly bring the nozzle down to the bed until a sheet of paper barely catches the nozzle when slid between it and the bed at (0,0). 
    1. Run M306 Z0
    1. Save the configuration with M500.
1. If you are using a less-capable firmware such as Marlin that does not permit saving probe results:
    1. Print and install the Mini kossel probing arrangement. 
    1. Consult another guide for configuring Marlin appropriately for a linear delta.
    1. When you have a good, working configuration, submit a pull request so it can be added ;) 
1. If you're using a Replicape:
    1. Figure out if Replicape permits saving probe/calibration. If it does, consult that documentation and prefer the workflow given for Smoothieboard. Otherwise, use the workflow given for Marlin.
    1. Submit a pull request with a working configuration so it can be available for other's use ;)
1. Finish any other assembly/filament loading steps.