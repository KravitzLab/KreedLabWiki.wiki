To get started:

- Arduino UNO (firmata flashed) to control stimulation device via pin-controlled TTL (laser, LED, auxillary device)
- Adafruit M0 board if you need to excite light in a certain frequency. You do not need this if you want light being constant ON when the mouse is in the stimulation chamber. 
- Top down camera tracking.
- Place preference arena with background to segment mouse coat color.
- Blue laser for ChR2 and green  laser for some inhibition experiments, such as inhibition with Arch.
- Fiber optic rotatory joint patch cables for optogenetics (it can prevent fiber damage from specimen movement in freely moving set up).
- Computer running [Bonsai RTPP script](https://github.com/KravitzLab/KreedLabWiki/blob/main/Files/BonsaiWorkflows/RTPP.bonsai)

Experimental execution:

- Run a 15 minute baseline period with no stimulation applied to either side
- Run a 30 minute ON period with stimulation applied to a specific side (left, right, arbitrary choice but keep track of the stimulated side)
- Save files, clean chamber for next mouse. 

Script tutorial: 
![image](https://github.com/user-attachments/assets/57e688cd-634e-46be-9c7c-b364715a3043)

![image](https://github.com/user-attachments/assets/b10ecf01-3ca7-4183-b2e6-ed0551be6f2b)
- We first apply a crop to fit the camera's tracking field of view to the dimensions of the arena. If we inspect the crop properties, we can see the dimensions of the cropped field in terms of pixels, the most important field here to check is the width, because we will use that information to determine when stimulation is triggered when the subject is at a specific point in the x/y space. Half of the width of the crop segments the arena symmetrically.
![image](https://github.com/user-attachments/assets/4e0ec038-8dff-4143-a5a4-745a28f7156e)
![image](https://github.com/user-attachments/assets/3c3b03fb-a135-4410-954d-1198085f3d7c)
![image](https://github.com/user-attachments/assets/72ae92d6-e327-491a-a9a6-45c050e25ea4)

- Adjust the HsvThreshold node to achieve the desired segmentation of your subject for centroid tracking. You can also play with the camera exposure settings and white balance as well. 

![image](https://github.com/user-attachments/assets/97b6a773-c353-4051-be59-a81d1a441760)
![image](https://github.com/user-attachments/assets/2bb19b43-0ef9-4fc2-9b26-4df4c6d0b3b4)
![image](https://github.com/user-attachments/assets/9fe94e2f-3692-49df-8bf4-4d68f9125621)

- The LessThanOrEqual node is important in setting when stimulation happens. You can see here it is configured at the half point (in pixels) of the crop x-dimensions (width). LessThanOrEqual configures the stimulation to be activated when the centroid x position is on the left side. You can change this node to GreaterThanOrEqual to flip the stimulation contingency to the right. When wiring up the hardware for triggering your stimulation device through Bonsai, be sure to set the correct COM port and pin based on your hardware wiring. 


Analysis: 
