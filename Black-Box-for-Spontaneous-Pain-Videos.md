# Parts & Files
This workflow is adapted from here-
https://github.com/rslivicki/PixelPaws/blob/master/hardware.md

## Bill of Materials
- **Camera:** [E-con Systems See3CAM_CU27 · SKU: CHLCC_BX_H02R1](https://www.e-consystems.com/usb-cameras/sony-starvis-imx462-ultra-low-light-camera.asp)
  - You can get either the enclosed ($199) or non-enclosed camera ($149).
  - If you choose to go with the non-enclosed camera, [this]() is the 3d-printed file I used.  



- **Box (enclosure):** [The Container Store – Acrylic Desktop File](https://www.containerstore.com/s/office/desktop-collections/clear-collection/acrylic-desktop-file/123d?productId=10027112)
- **3D print – Camera mount:** [Tinkercad design](https://www.tinkercad.com/things/2Zaoh6YNM73-amazing-snicket-lahdi/edit?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2F3d&sharecode=6NCJYJn10FJkAEXLQbLGVt45wWzllhXhGEoTs0i4Jlo)
- **3D print – Water bottle holder:** [Tinkercad design](https://www.tinkercad.com/things/5yj5d4jefT4-smashing-turing-jarv/edit?returnTo=%2Fthings%2F5yj5d4jefT4-smashing-turing-jarv&sharecode=lMRbdOueWHcqXHDD1G6AA1slqNB5Qh88jHX1AmoDO1A)

---

## Print Files
<details>
  <summary><strong>Camera Mount</strong> (click to expand)</summary>

- Source: Tinkercad → “Amazing Snicket Lahdi”  
- Link: https://www.tinkercad.com/things/2Zaoh6YNM73-…  
- Suggested material: PLA or PETG  
- Draft settings (typical):
  - Layer height: 0.20 mm  
  - Perimeters: 3  
  - Infill: 20–30%  
  - Supports: As needed for overhangs  
  - Brim: Optional for bed adhesion
</details>

<details>
  <summary><strong>Water Bottle Holder</strong> (click to expand)</summary>

- Source: Tinkercad → “Smashing Turing Jarv”  
- Link: https://www.tinkercad.com/things/5yj5d4jefT4-…  
- Suggested material: PETG (better impact resistance)  
- Draft settings (typical):
  - Layer height: 0.28 mm  
  - Perimeters: 3–4  
  - Infill: 30–40%  
  - Supports: None or minimal, depending on orientation  
  - Brim: Optional
</details>

---

## Vendors
<details>
  <summary><strong>Camera</strong> — Arducam 1080P Day/Night USB</summary>

- Product page: https://www.amazon.com/dp/B0829HZ3Q7  
- Notes: USB UVC, day/night auto-switching IR cut filter
</details>

<details>
  <summary><strong>Enclosure</strong> — Acrylic Desktop File Box</summary>

- Product page: https://www.containerstore.com/s/office/desktop-collections/clear-collection/acrylic-desktop-file/123d?productId=10027112  
- Notes: Clear acrylic; works as a compact housing
</details>

---

## Quick Setup
1. Print the **camera mount** and **bottle holder** with the settings above.  
2. Seat the Arducam in the printed mount; check USB cable strain relief.  
3. Place both prints into the acrylic box; verify camera FOV and stability.  
4. Connect via USB; confirm OS recognizes a UVC camera (no driver needed on most systems).  

> Tip: If you plan to share files publicly, export STLs from Tinkercad and attach them to this repo release.
