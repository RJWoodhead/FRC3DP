My summer 2026 project was designing some compact turreted shooters. I ended up with both a large dual-motor shooter (sized for the 2026 game) and a small single-motor shooter (sized for whiffle-balls). It is intended that the frame parts are to be cut out of aluminum or polycarbonate, though if you don't have a CNC router, you could print them and use the printed version as a template. I did get a little fancy with the skeletonization of these parts.

The hoods are controlled by a servo, and the Rev Programmable servos are an excellent choice since you can program them with endstops. You can also mount a rotation sensor for more accurate hood sensing.

These designs are highly parametric so you can adjust them for ball sizes, compression, etc. However, doing this is likely to cause some features to break because the interactions are so complicated. I strongly suggest moving the timeline back to just after the global Elevation sketch when changing the main parameters, since you'll need to mess around with belt lengths, pulley choices, and so on to get a configuration where the motors don't break through the front of the chute. You'll also need to manually recompute the sketch (in the parameters dialog) until the sketch stabilizes. There's apparently a circular reference somewhere that needs to iterate into the final position, but I can't find it and it may be a Fusion peculiarity beyond user control.

The weird stalk that extends up to the axis of rotation of the turret is a wire guide. Rather than use a cable chain, this design requires a little more vertical headroom. The idea is that you have a cable guide attached to the fixed chassis in the turret deadzone that projects out to just above the cup of the stalk, and you route all the wires through it, leaving enough slack that the wires can twist as the turret rotates.

The thin arms that stabilize the sliding part of the hood and rotate around the impeller axis can be printed, they aren't under much stress.

The larger ("compact") shooter can be powered by either Neo Vortexes or Krakens, btw.

![](Images/Compact1.jpg)

![](Images/Compact2.jpg)

![](Images/Mini1.jpg)

![](Images/Mini2.jpg)