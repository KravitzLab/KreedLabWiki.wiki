# Parts & Files
This workflow is adapted from here-
https://github.com/rslivicki/PixelPaws/blob/master/hardware.md
  - The only difference is we used a smaller sized camera box. Everything else should be the same.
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
We use [OBS Studio](https://obsproject.com/download) to record these videos. Once the software is downloaded, you also need to install this [Source Record](https://obsproject.com/forum/resources/source-record.1285/) extension so that you can save the combined video, as well as separate raw files from each camera before combining.
- For those who are super curious, watch [this](https://www.youtube.com/watch?v=1X7aj-0LExI) YouTube video.

We kept our behavior boxes inside [this IKEA cabinet](https://www.ikea.com/us/en/p/brimnes-cabinet-with-doors-black-80300660/) and added [this drawer slider] from Amazon for easier set up the day of recordings.

---
## Quick Setup specific to Kreed Lab
1. Turn on the switch on the side of the cabinet to switch on the IR lights.