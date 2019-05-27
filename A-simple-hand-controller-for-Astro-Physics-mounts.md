# Introduction

It is well-known, that the new GTOCP4 control box can be controlled with a phone or a pad. However, I really like the feel of real buttons in a controller rather than using "virtual" buttons on a phone or pad. This means that the only solution that Astro-Physics (AP) has for people like me is to buy their AP keypad.

If I had the AP keypad, I will mainly use it for Polar aligning with PoleMaster and for recalibrating (which is the same as syncing for all other mounts). After polar alignment and recalibrating, PHD2 will be used for guiding the scope. Therefore, the AP keypad will only be used at the start of my imaging session, and no more. Thus, it is hard for me to justify spending $1000 for an AP keypad which I will hardly use. I had to figure out a solution.

And here's my solution:

* I have built a simple hand controller for my Mach1GTO. Its purpose is not to replace the AP keypad because it does not initialize the CP4, have any star database or goto capability etc. My goal is to just move the mount for calibrating the mount to a star and be compatible with PoleMaster.

# Build goals
I have based the hand controller around an [Arduino Pro Micro 3.3V/8 MHz](https://www.sparkfun.com/products/12587) and an [OLED display](https://www.ebay.com/itm/0-66-OLED-Display-Module-7pin-64x48-Screen-SPI-I2C-3-3-5V-for-Arduino-AVR-STM32/311968961516?_trkparms=aid%3D111001%26algo%3DREC.SEED%26ao%3D1%26asc%3D51025%26meid%3Dd4485726d0e34c16a699dcc92951db6e%26pid%3D100675%26rk%3D5%26rkt%3D15%26sd%3D323141166313%26itm%3D311968961516&_trksid=p2481888.c100675.m4236&_trkparms=pageci%3Ada1189f9-3ac9-11e8-906e-74dbd1800d52%7Cparentrq%3Aa2cf6cb51620ab6ac78552f3fffc49d7%7Ciid%3A1). My input to the controller is from a [thumb joystick](https://www.sparkfun.com/products/9032) and two push buttons. My goal is to make the controller for around $200 or less. My goal was, in fact, achieved. My final cost as presented in the [bill of materials](https://github.com/cytan299/ap_hand_controller/tree/master/bom) is about $150.

# How to build
I have a written an [assembly manual](https://github.com/cytan299/ap_hand_controller/tree/master/howto) as a guide for building it.

# How to use
I have also written a [user manual](https://github.com/cytan299/ap_hand_controller/tree/master/user_manual) that goes through all the options available in the hand controller.

# Bugs and Suggestions

You can submit bugs and suggestions via the [issues tab](https://github.com/cytan299/ap_hand_controller/issues).

# Copyright
All the software, documentation, hardware that I have written is copyright 2018 C.Y. Tan.

All software is released under GPLv3

All documentation is released under:
* Creative Commons Attribution-ShareAlike 3.0 Unported License
* GNU Free Documentation License, Version 1.3
* Creative Commons Attribution-ShareAlike 4.0 International License

All hardware is released under CERN Hardware Open License v1.2


 

