#Components List - ~180mm diameter print bed.
* Heatbed/plate 
    * https://www.amazon.com/gp/product/B019CUYCDY
    * https://www.amazon.com/gp/product/B019D3VZYE
* Arms
    * https://www.amazon.com/gp/product/B00JNMC3K6
        * The ball ends were a bit loose in their sockets.
    * https://www.amazon.com/gp/product/B01HIR58E0 
        * These seem to be stiffer in the joints, at least the ones I got. Recommended.
* Fasteners
    * Wood Screws - at least 48-64
    * M5x20 - 36
    * M5x25 - 18
    * M5x40 - 3
    * M5 nuts - at least 14
    * M3x20 - 18
    * M3x10 - 10
    * M4x50 - 2
    * M4 nuts - 2
    * #6-32x5/8" machine screws - 6
        * Note: I have found these to be perfect to self-tap into the effector's mounting holes and to be ideal for 
          self-tapping into the heatbed plate linked above. M3x20 can be subsituted for the effector (with matching
          M3 nuts).
    * #4x3/8" wood screws - 3
        * Note: These are for securing the headbed plate to the side walls. M3 or M3.5 should be sufficient 
          as well. M4 is too big to fit through the holes. 
* Bearings
    * 625zz - 6
* Frame
    * Shelving Track 
        * http://www.homedepot.com/p/ClosetMaid-ShelfTrack-30-in-x-1-in-White-Track-Bracket-2801/100028761
        * Adjust the dimensions in inc/configuration.scad if you want to use other track designs.
* Zip ties
    * 8", 4-8
    * 4", at least 20. More for wire management purposes (or spares). 

* Electronics
    * [Smoothieboard :)](http://smoothieware.org)
    * [3 small microswitches, with or without arm](https://www.digikey.com/product-detail/en/e-switch/MS0850502F020S1A/EG4542-ND/1628279)
    * [Large microswitch - TF2CHK6SP0010C](https://www.digikey.com/product-detail/en/c-k-components/TF2CHK6SP0010C/CKN10566-ND/5051913)
    * Appropriate Power supply.
    * Wire/cabling and connectors. 
        * My cabling was mainly 18ga 4-conductor cables from the local home improvement store.
        * My preferred connectors are T&E AMP Mate'n'Lok connectors (3mm pitch)
    * [5:1 gearbox stepper motor](http://www.omc-stepperonline.com/gear-ratio-51-planetary-gearbox-with-nema-17-stepper-motor-17hs130404spg5-p-140.html)
    * 8mm bore extruder hobbed gear. 
* Mechanical
    * 3 NEMA17 stepper motors, around 1.5A per phase @ 1-5V, at least 62oz.in (0.44Nm, 4.5kg.cm) torque.
    * 3 16T GT2 pulleys.
    * Sufficient GT2 belt for the tower height, subtract 30-50mm from the tower height and multiply by 2.

# Helpful tools
* Soldering Iron (for heat-setting nuts into plastic)
* Pin Vise (for making/widening pilot holes)
* Hex key set
* Screwdriver
* Pliers
* PTFE Dry spray lube
* [Crimping tool](http://www.hobbyking.com/hobbyking/store/__13446__HobbyKing_JST_SH_Connector_Crimping_Tool.html)

# Printed parts

* [Side walls](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/attach-points.stl) - 2
* [Vertices](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/vertex.stl) - 6 of the simple vertices, 3 of the pulley and motor vertices.
* [Shims](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/shim.stl) - 3 of the long shims, 9 of the short shims. 
* [Slides](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/slide.stl) - 3
* [Belt pulleys](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/pulley.stl) - 3
* [Glass Retention Clips](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/retaining_wedge.stl)
* [J-Head length probe mount](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/jhead_probe.stl)
    * This is only really useful if using Smoothieboard or a similar electronics system (Azteeg X5) that permits saving the probe results from autocalibration.
    * If using Marlin, use a probe arrangement compatible with the Mini Kossel.
* [Smoothieboard mounting plate](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/smoothiemount.stl)
* [Effector](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/effector.stl)
    * This is sized for a groovemount (J-Head or compatible) with a ring-sized push-in PTFE tube coupling. 
    * [Example](http://e3d-online.com/Mechanical/Bowden/Embedded-Bowden-Couplings-For-Plastic-1.75mm-Filament)
* [Extruder](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/gearhead.stl) - Gearhead extruder by Trinity Labs ([Thingiverse](http://www.thingiverse.com/thing:35777))
* [PTC mounting bracket](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/ptc.stl) for extruder.
* [Spool holder](https://github.com/lordofhyphens/hexydelta-solid/blob/master/STL/spool.stl)