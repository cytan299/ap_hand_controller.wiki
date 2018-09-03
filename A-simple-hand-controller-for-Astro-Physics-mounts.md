# Introduction

It is well-known, that the new GTOCP4 control box can be controlled with a phone or a pad. However, I really like the feel of real buttons in a controller rather than using "virtual" buttons on a phone or pad. This means that the only solution that Astro-Physics (AP) has for people like me is to buy their AP keypad.

If I had the AP keypad, I will mainly use it for Polar aligning with PoleMaster and for recalibrating (which is the same as syncing for all other mounts). After polar alignment and recalibrating, PHD2 will be used for guiding the scope. Therefore, the AP keypad will only be used at the start of my imaging session, and no more. Thus, it is hard for me to justify spending $1000 for an AP keypad when I will hardly use. I had to figure out a solution.

And here's my solution:

* I have built a simple hand controller for my Mach1GTO. Its purpose is not to replace the AP keypad because it does not initialize the CP4, have any star database or goto capability etc. My goal is to just move the mount for calibrating the mount to a star and be compatible with PoleMaster.

# Build goals
The hand controller is based around an [Arduino Pro Micro 3.3V/8 MHz](https://www.sparkfun.com/products/12587). The input to the controller is from a joystick and two buttons. The goal is to make the controller for around $200.

