To get started:

- Arduino UNO (firmata flashed) to control stimulation device via pin-controlled TTL (laser, LED, auxillary device)
- Top down camera tracking
- Place preference arena with background to segment mouse coat color
- Computer running Bonsai RTPP script, find it here: (https://github.com/KravitzLab/KreedLabWiki/blob/main/Files/BonsaiWorkflows/RTPP.bonsai)

Experimental execution:

- Run a 15 minute baseline period with no stimulation applied to either side
- Run a 30 minute ON period with stimulation applied to a specific side (left, right, arbitrary choice but keep track of the stimulated side)
- Save files, clean chamber for next mouse. 

Script tutorial: 
![image](https://github.com/user-attachments/assets/57e688cd-634e-46be-9c7c-b364715a3043)

- We first apply a crop to fit the camera's tracking field of view to the dimensions of the arena. If we inspect the crop properties, we can see the dimensions of the cropped field in terms of pixels, the most important field here to check is the width, because we will use that information to determine when stimulation is triggered when the subject is at a specific point in the x/y space. Half of the width of the crop segments the arena symmetrically.
![image](https://github.com/user-attachments/assets/b10ecf01-3ca7-4183-b2e6-ed0551be6f2b)



Analysis: 
