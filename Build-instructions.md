We here gather some of the instructions necessary to build the 3D scanner. Since we rely on the X-carve for the moving arm part and its instructions may evolve, we prefer to provide links:

* before 2016 orders: [xcarve v2015](http://x-carve-instructions.inventables.com/xcarve2015/)
* actual: [1000mm version](http://x-carve-instructions.inventables.com/1000mm/)

# Electronics

## gShield

Source:
https://synthetos.com/project/grblshield

### Wire the Stepper Cable to the gShield

Once you’ve determined which stepper cable belongs to which axis you can wire them into the gShield. First loosen all of the screws on the gShield (they will jump a thread when they are fully loose, but they won’t come out of the terminal blocks.)

The gShield is marked “X,” “Y,” and “Z.” Wire the stepper cable according to the markings on the shield and order your wires (from left to right) black, green, white, red.

![gShield motor wire](https://dzevsq2emy08i.cloudfront.net/paperclip/project_instruction_image_uploaded_images/718/original/1096.jpg?1424475165)

Check out this diagram for clarification.

![gShield wiring diagram](http://x-carve-instructions.inventables.com/xcarve2015/step14/wiring-diagram2_copy.jpg)


### Mount the gShield

Now push the gShield onto the Arduino. There are pins on the gShield that go into the headers of the Arduino.

![gShield Arduino mount](https://dzevsq2emy08i.cloudfront.net/paperclip/project_instruction_image_uploaded_images/722/original/1117.jpg?1424475531)

### 24V Fan mount (optional)

If you want, you can add a 24V fan to cool the shield. Uses the 24V pins on the gShield as shown in the picture below:

![Optional fan mount](https://dzevsq2emy08i.cloudfront.net/paperclip/project_instruction_image_uploaded_images/727/original/1129.jpg?1424475663)

Loosen the screws in the power terminal of the gShield and insert the red twisted pair into Vmot and the black twisted pair into Gnd.

### Connect Limit Switches to gShield

Crimp the white ends of each limit switch wire pair. **The order of the white wires from left to right is X, Y, Z. The first, sixth, and eighth slots are left EMPTY.**

![Limit switches wiring diagram](http://x-carve-instructions.inventables.com/xcarve2015/step14/wiring-diagram-limit-switches.jpg)

Pin mapping:
* D9: x-limit (red)
* D10: y-limit (red)
* D12: z-limit (red)
* GND: ground (all 3)

### Power the gShield

Loosen the screws in the power terminal of the gShield and insert the red twisted pair into Vmot and the black twisted pair into Gnd. This is similar to the optional 24V fan.

Note: this will also power the Arduino.
