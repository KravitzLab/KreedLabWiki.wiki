This page describes a cheap and simple device that can be attached to an oscilloscope (or patch rig, etc) to record the timing of light output from a fiber optic.  It is not going to be great for measuring quantitative mW or anything, but it can be used to measure timing of pulses really accurately.

It uses a BPW34 photodiode (~$2 each, widely available) connected directly to a BNC plug, with a 1KOhm resistor across the pins.
<img width="300" alt="image" src="https://github.com/user-attachments/assets/c9aab5a0-3c82-4e6d-9f66-77f74a5ae96c" />

Soldering photos here:  
<img width="300" alt="image" src="https://github.com/user-attachments/assets/daf2c74c-ecaa-4ba0-a9b9-a39a467c8858" />  
<img width="300"  alt="image" src="https://github.com/user-attachments/assets/161f0bba-ec4f-4fbd-aef3-cb8952ea4ae3" />



You can also enclose it in a tasty case :)  ([TinkerCAD designs here](https://www.tinkercad.com/things/9jQlazZMWQU-light-sensor-fruits))   
<img width="300" alt="image" src="https://github.com/user-attachments/assets/49ff9194-03b7-4cc2-a417-c418e6504ea7" />

To use, attach the device to an oscilloscope with a BNC cable, and shine your patch cord at the BPW34 photodiode. 
<img width="300" alt="image" src="https://github.com/user-attachments/assets/1a2b309f-6543-4cc8-879d-37d0004a3915" />

Configure the ossciloscope range and scale to show your pulse.  Here, we are capturing 1ms pulses from an Arduino in the blue channel, and recording light power from the BPW34 on the yellow channel. Don't worry about the amplitude - that's not accurate, but the timing of the shape is!  
<img width="300" alt="image" src="https://github.com/user-attachments/assets/9e622382-0e57-49a4-ab76-2a2dcecbb434" />

From this, we learned that ThorLabs LEDs can produce 1ms pulses with high fidelity, but they can't produce 0.1ms pulses (or we can't measure them but either way use caution and validate if trying to make trains with sub-ms pulse widths!).




