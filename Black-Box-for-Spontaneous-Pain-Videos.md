# Parts & Files
This workflow is adapted from here-
https://github.com/rslivicki/PixelPaws/blob/master/hardware.md
  - The only difference is we used a smaller sized camera box. Everything else should be the same.

<img width="554" height="378" alt="blackbox" src="https://github.com/user-attachments/assets/79251b81-1d60-4555-9335-57046bbad747" />

> Pictured here is what our setup looks like inside the cabinet. Note that the box on the right is pulled out.

## Bill of Materials (adapted)
- **Camera:** [E-con Systems See3CAM_CU27 · SKU: CHLCC_BX_H02R1](https://www.e-consystems.com/usb-cameras/sony-starvis-imx462-ultra-low-light-camera.asp)
  - You can get either the enclosed ($199) or non-enclosed camera ($149).
  - If you choose to go with the non-enclosed camera, [this](https://www.tinkercad.com/things/goZ18qcG49P-see3camcu27casing?sharecode=LDL0_HJwNbFPs6JSOoEphhu_e4VZkE8zvJOpceY1tAg) is the 3d-printed file I used. Or you can design your own enclosure.
- **Lens:** [Marshall Electronics M12-Mount 2.8-12mm IR Varifocal Lens MFR #CV-2812-3MP](https://www.bhphotovideo.com/c/product/1428706-REG/marshall_electronics_cv_2812_3mp_m12_2_8_12mm_f_1_4_3mp.html)
  - The camera already came with a different lens, so you just need to remove the original one and replace with this one.
  - These are manual focus, so you do need to adjust the focus when you initially set it up. Once set DO NOT change the focus.
- **3D printing filament:** [Amazon - Overture 4KG Bundle PLA Plus (PLA+)](https://a.co/d/09crz8Hh)
- **Clear acrylic view panel:** [Amazon - 7x7x1/8 plexiglass sheets](https://a.co/d/001FSFYH)
- **LED strip light power supply:** [Amazon - 12V 2A LED Power Supply](https://a.co/d/08dY5NYm)
- **IR LED strip light:** [Amazon - 12 Volt 850nm LED Strip Light](https://a.co/d/09OwE8kF)

---

## Print Files (adapted for smaller camera box)
<details>
  <summary><strong>Bottom of the camera box and bottom tray </strong> (click to expand)</summary>

- Link: [Original size and modified smaller bottom camera box](https://www.tinkercad.com/things/7i15P19CxMZ-bottomoffilmingboxoriginalandsmaller?sharecode=8M90sItPfetvUNCFNzbJi7a-MOIDfp3bCHOAlbDKZfg)
- Suggested material: PLA+
- We printed on Bambu Lab X1C using the default "0.20mm Standard @BBL X1C" setting. 
</details>

<details>
  <summary><strong>Top of the camera box </strong> (click to expand)</summary>

- Link: [Original size and modified smaller top camera box](https://www.tinkercad.com/things/fyvbNfjo6r2-topoffilmingboxoriginalandsmall?sharecode=V_REzQUozHeUk0lt1UD6Hho9EjiqgoorJglbr0xL6EU)
- Suggested material: PLA+
- We printed on Bambu Lab X1C using the default "0.20mm Standard @BBL X1C" setting, with auto tree support. 
</details>

<details>
  <summary><strong>Mouse holder box with lid </strong> (click to expand)</summary>

- Link: [Black box mouse holder with lid](https://www.tinkercad.com/things/fwakTy3VY3r-blackboxmouseholder?sharecode=KQSgUWioGEZ9gA3fWkness1CYvCFn-vp3_Ff-WV5JjM)
- We poked a whole at the top to allow for a patch cord to pass through. Feel free to modify it however you'd like.
- Suggested material: PLA+
- We printed on Bambu Lab X1C using the default "0.20mm Standard @BBL X1C" setting. 
</details>

---
## More notes on the physical set up
- We use [OBS Studio](https://obsproject.com/download) to record these videos. Once the software is downloaded, you also need to install this [Source Record](https://obsproject.com/forum/resources/source-record.1285/) extension so that you can save the combined video, as well as separate raw files from each camera before combining.
  - For those who are super curious, watch [this](https://www.youtube.com/watch?v=1X7aj-0LExI) YouTube video.

- We kept our behavior boxes inside [this IKEA cabinet](https://www.ikea.com/us/en/p/brimnes-cabinet-with-doors-black-80300660/) and added [this adhesive drawer slider](https://a.co/d/00WJgs6A) from Amazon for easier setup the day of recordings.
  - We also marked on the view panel with a sharpie to indicate where the mouse holder box should be to make it easier to position them. 


---
## Recording videos (instructions specific to Kreed Lab)
**[Recommended] Setup for video acquisition using PawCapture**
> Ask rich from rob's lab for specific help with the GUI

1. Turn on the switch on the left side of the cabinet to switch on the IR lights.

2. Open Paw Capture GUI. Both cameras should already be added in there. 
<img width="640" height="311" alt="image" src="https://github.com/user-attachments/assets/38885ada-82e5-4ac5-9b91-85a5c4834ca4" />

3. Load the profile named "CreedLab_HW_2cams".

4. Change the output file directory to where you want your videos to be saved to.

5. Once you're done setting these things above, you're ready to record! 
    - After you place the mouse inside the mouse holder, adjust it so that the box is within the marked boundaries on the acrylic sheet.

6. To clean up, make sure you use **soap and water only (no alcohol)** to clean the view panel and the mouse holder. 
    - Unfortunately, 70% ethanol smudges the acrylic panel and melts away the 3d printed enclosure...

7. When you're done for the day, **please shut off everything**, including the IR lights and the computer. Failure to do so will lead to overheating and a very disappointed look from Habby. Make sure to backup your video files onto a hard drive or on box.  

**[Follow these only if the other way doesn't work] Setup for video acquisition using OBS Studio**
1. Turn on the switch on the left side of the cabinet to switch on the IR lights.

2. Open OBS Studio. Both cameras should already be added in there. 
<img width="619" height="307" alt="Capture" src="https://github.com/user-attachments/assets/a3762def-9af0-4e38-aa13-5d83f692a92b" />

3. Double check the camera settings by double-click on the source, then click on "configure video". Everything should be left as default, except for "Contrast" (set it to the highest) and "Saturation" (set it to the lowest). Also under "Camera Control", set "Exposure" to the lowest. Do this for all video sources.
<img width="722" height="447.5" alt="Capture1" src="https://github.com/user-attachments/assets/371ca178-5245-44d1-b012-47332c6f3606" />

> Note that this is where you can also change the resolution as well as the FPS. We set the resolution to "1280x720" and FPS to "Match Output FPS" so that the combined videos and raw individual videos have the same FPS. 

4. Verify that the output settings are set properly.
    - On the main screen, go to "File" > "Settings" > "Output" > "Recording", you can change your recording path there. 
    - If you would like to change the FPS, go to "File" > "Settings" > "Video" > "Common FPS Values". Please change the FPS setting here only so that the raw individual videos all have the same FPS. We use "60" here. 
    - For individual sources, click on the source name and then click on "Filters". As pictured below as an example, click on "camera_right" to either change the path or the filename. 
<img width="559.5" height="394.5" alt="Capture2" src="https://github.com/user-attachments/assets/d31897b6-1512-47e2-a135-fab31cc11ec3" />

5. Once you're done setting these things above, you're ready to record! Note that you should only need to set the above once at the beginning of the recording day. 
    - After you place the mouse inside the mouse holder, adjust it so that the box is within the marked boundaries on the acrylic sheet.
    - Simply click "Start Recording" and wait for however long you'd like to record them for. I record for at least 30 minutes.

6. To clean up, make sure you use **soap and water only (no alcohol)** to clean the view panel and the mouse holder. 
    - Unfortunately, 70% ethanol smudges the acrylic panel and melts away the 3d printed enclosure...

7. When you're done for the day, **please shut off everything**, including the IR lights and the computer. Failure to do so will lead to overheating and a very disappointed look from Habby. Make sure to backup your video files onto a hard drive or on box.  