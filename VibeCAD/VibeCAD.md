I've recently been exploring using AI tools (Codex and Astra) to do CAD design, and I've been quite impressed. It really decouples "knowing what you want" from "knowing how to do that in Fusion".

All of the designs that appear here were created almost entirely by prompting. The only time I did manual operations in Fusion was when I'd run into a usage limit (I was just using a $20 plan) and didn't want to wait, but I was careful to limit those to things that could easily be prompted.

![](Images/Chassis.jpg)

The Chassis is a parametric version of the standard FRC chassis using Mk5n swerve modules. The top panels are intended to be riveted in place, whereas the bottom panels are attached using rivnuts. Our team likes to mount electronics to the underside of the top panels. We don't have a CNC capable of cutting a full-sized chassis plate, so they are split into smaller plates with tabs to connect to the frame rails. One issue is that if you modify the size of the frame or position of the internal rails, it is possible that the tabs won't get updated correctly. However, the AI is able to rebuild the model to fix this.

![](Images/Chassis2.jpg)

The only manual work done on this project was positioning the battery, and that was mostly because I wanted to practice using constraints.

There are a bunch of guide and instruction files the AI generated to permit handoff to another AI. Also included is a first attempt at using this design project as a socratic teaching tool.