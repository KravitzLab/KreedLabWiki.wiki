**To get started**:

- Arduino UNO (firmata flashed) to control stimulation device via pin-controlled TTL (laser, LED, auxillary device)
<img width="488" height="374" alt="Screenshot 2025-10-07 225746" src="https://github.com/user-attachments/assets/0e405d0d-4a62-4d4b-bd3b-e4e9b9f4fe9c" />

- Adafruit M0 board if you need to excite light in a certain frequency. You do not need this if you want light being constant ON when the mouse is in the stimulation chamber. 
- Top down camera tracking.
- Place preference arena with background to segment mouse coat color.
- Blue laser for ChR2 and green  laser for some inhibition experiments, such as inhibition with Arch.
- Fiber optic rotatory joint patch cables for optogenetics (it can prevent fiber damage from specimen movement in freely moving set up).
- Computer running [Bonsai RTPP script](https://github.com/KravitzLab/KreedLabWiki/blob/main/Files/BonsaiWorkflows/RTPPupdated.bonsai)

**Experimental execution**:

- Run a 15 minute baseline period with no stimulation applied to either side
- Run a 30 minute ON period with stimulation applied to a specific side (left, right, arbitrary choice but keep track of the stimulated side)
- Save files, clean chamber for next mouse. 

**Script tutorial**: 

![image](https://github.com/user-attachments/assets/57e688cd-634e-46be-9c7c-b364715a3043)

- Connect the camera to PC/laptop

![image](https://github.com/user-attachments/assets/72ae92d6-e327-491a-a9a6-45c050e25ea4)

- We first apply a crop to fit the camera's tracking field of view to the dimensions of the arena. If we inspect the crop properties, we can see the dimensions of the cropped field in terms of pixels, the most important field here to check is the width, because we will use that information to determine when stimulation is triggered when the subject is at a specific point in the x/y space. Half of the width of the crop segments the arena symmetrically. The update RTPP workflow moves this crop to before the split so that only the cropped portion of the frame is saved to decrease file size.

![image](https://github.com/user-attachments/assets/b10ecf01-3ca7-4183-b2e6-ed0551be6f2b)

- Adjust the HsvThreshold node to achieve the desired segmentation of your subject for centroid tracking. You can also play with the camera exposure settings and white balance as well. 

![image](https://github.com/user-attachments/assets/4e0ec038-8dff-4143-a5a4-745a28f7156e)
![image](https://github.com/user-attachments/assets/3c3b03fb-a135-4410-954d-1198085f3d7c)

- Find contour: set the MinArea to get rid of noisy dots.

<img width="284" height="131" alt="image" src="https://github.com/user-attachments/assets/7ac9cd89-60d0-4001-98b3-cc5ffe1f83fe" />

- The LessThanOrEqual node is important in setting when stimulation happens. You can see here it is configured at the half point (in pixels) of the crop x-dimensions (width). LessThanOrEqual configures the stimulation to be activated when the centroid x position is on the left side. You can change this node to GreaterThanOrEqual to flip the stimulation contingency to the right. When wiring up the hardware for triggering your stimulation device through Bonsai, be sure to set the correct COM port and pin based on your hardware wiring. 

![image](https://github.com/user-attachments/assets/97b6a773-c353-4051-be59-a81d1a441760)
![image](https://github.com/user-attachments/assets/2bb19b43-0ef9-4fc2-9b26-4df4c6d0b3b4)
![image](https://github.com/user-attachments/assets/9fe94e2f-3692-49df-8bf4-4d68f9125621)

- CsvWriter: set the CSV file name and where it should be stored. Must add the file extension (.csv) to the end of the file name.  See [BonsaiHeaders](https://github.com/KravitzLab/KreedLabWiki/wiki/BonsaiHeaders) for information on how to set CSV column headers.

- VideoWriter: set the video file name and where it should be stored. Must add the file extension (.avi) to the end of the file name. FourCC determines the compression codec and should be set to FMP4. FrameSize is capable of downscaling resolution (ie 1080p to 480p) but FrameRate cannot alter the FPS. If you change the frame rate from the camera default, it will simply change the playback speed instead of dropping frames.

**Tutorials for trigger laser at certain frequency**:

- Flash M0 board with the example code for 20Hz stimulation, 10ms pulse width. 

<img width="508" height="260" alt="image" src="https://github.com/user-attachments/assets/6f6a91c7-7c1c-4587-8fc3-058cfeec4b5a" />


- Wire the UNO with M0
- Connect the UNO board to the PC and connect the M0 board to the laser driver.


**Potential Issues and tips**:
-  Use a spare mouse to check your setting. You should see the centroid is on the mouse and you can see the DigitalOutput change from 1 to 0 when the mouse crosses the chamber. After this, you can turn on the laer driver to confirm that the laser is ON when the mouse travel to the stimulation chamber.
<img width="288" height="193" alt="image" src="https://github.com/user-attachments/assets/0282420d-50a3-417d-bda0-2ed433c99dd7" />
 

- Check the **laser power** (check relevant paper for proper parameters). BE VERY CAREFUL WITH LASER. NEVER POINT IT TOWARDS SOMETHING REFLECTIVE.


- If you do not find Firmata in the File - Example code, install Firmata first in the library manager.  

- If you open the Bonsai RTPP scrip and find the script looks like what is shown in the screenshot attached below, you need to install several packages in Manage Packages. **Some packages to install**: Bonsai.StarterPack; Bonsai.Arduino; Bonsai.Video; Bonsai.Video.Desgin; Bonsai.FFmpeg; Bonsai.Scripting.Expressions
<img width="459" height="166" alt="image" src="https://github.com/user-attachments/assets/8904444c-a2cf-42d2-9a52-7c4365c840a4" />


Analysis: 
