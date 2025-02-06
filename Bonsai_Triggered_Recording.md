1. Open the "singleTriggeredCamera" workflow, available [here](https://github.com/KravitzLab/KreedLabWiki/blob/main/Files/BonsaiWorkflows/singleTriggeredCamera_b.bonsai).  This workflow will monitor a camera, and when a pulse is detected on an Arduino pin it will record a video that starts N seconds before the pulse, and records for M seconds after. <br>

2. Plug in a USB camera and Arduino via USB.  Make sure the Arduino is flashed with "Firmata Standard" code (it's in the Arduino IDE examples).  
![image](https://github.com/user-attachments/assets/ebb8fb7f-c830-4c67-a419-248a8af6dca6)

Also make sure the Digital Input node has the correct port and pin settings for the Arduino<br>
![image](https://github.com/user-attachments/assets/1974fb2d-fe57-46f4-9e99-65d0c00b5265)

3. Check that the correct camera is selected.  This is set by changing the "Index" argument in VideoCaptureDevice, you may see the name of the camera pop up, but if not just try changing the index to 0, 1, or 2 and see which camera shows up. <br>
![image](https://github.com/user-attachments/assets/b98b045f-ad9a-450d-b35f-340ee100b4b6)

4. Open the "Select Many" node and make sure the VideoWriter path is set to where you want to write videos.  It is critical to give the file an extension, ie: ".avi", so a full path might be: Yiru\TriggeredSocialVideos\SocialVideo.avi <br>
![image](https://github.com/user-attachments/assets/057336f4-0429-4efe-85f5-b4ef71a9ee93)

5. If you want to set the duration of the video before the pulse change the "Delay" node:<br>
![image](https://github.com/user-attachments/assets/103c1fad-791a-4190-abc6-bedd3e06559d)

6. If you want to change the duration of the video after the pulse change the "WindowTrigger" node:<br>
![image](https://github.com/user-attachments/assets/593f4d2b-2c4a-40c3-aa46-8425eaac9525)

7. If you open the "Crop" node you can see the live view of the camera, and if you open the "VideoWriter" node when triggered you will see what's being  written to the video file (this will start seconds before the pulse)<br>
![image](https://github.com/user-attachments/assets/4f49bf6a-97ba-40ba-9aa4-a1c33fd1bdf8)

8. This script will result in a library of videos, recorded for each pulse:<br>
![image](https://github.com/user-attachments/assets/3a232c83-b34e-4563-a734-5084a1cefafd)


