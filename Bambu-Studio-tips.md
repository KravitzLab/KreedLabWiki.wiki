Bambu
# Setting Up and Using Bambu Studio

**[Bambu Studio](https://bambulab.com/en/download/studio)** is the slicing software used to prepare 3D designs (STL or 3MF files) for printing on our **Bambu brand 3D printers** such as the P1S, X1C, and X1Carbon.

Follow these steps and tips to achieve reliable, high-quality prints:

---

## 1. Try the default settings first
The default profiles in Bambu Studio are tuned very well for most materials and printers.  
Avoid changing parameters unless you have a specific reason to do so.  



---

## 2. Choose the best print orientation
The printer builds objects vertically, layer by layer.  
Rotate and position your model to **minimize overhangs** and surfaces that would require heavy support structures.  
Bambu provides a tool for Auto Orienting to what it determines to be the best face for it to print from.    
<img width="234" height="90" alt="image" src="https://github.com/user-attachments/assets/b9acdc68-6aec-4545-81df-18dbb0948fa1" />

![Orientation Example](https://github.com/user-attachments/assets/678c47c9-749c-4096-b350-c81fe1722777)  

---

## 3. Use minimal supports
Supports take extra time and filament and can be difficult to remove.  
We recommend **painting supports manually** rather than relying on automatic generation, which tends to overdo it.

To do this:
1. Click the **“Support Painting”** tool.  
2. Select the **“Fill Tool.”**  
3. Paint only the overhangs you actually need to support.

A good rule of thumb is to **support surfaces with >10° angles** — for example, a 45° incline usually needs no support.

![Manual Supports](https://github.com/user-attachments/assets/4cdb1483-91e0-4d4e-89d5-ac44d14b64e9)  
![Painted Supports](https://github.com/user-attachments/assets/77abb864-9229-456e-9a28-edf527647e1b)

---

## 4. Use support filament (X1C only)
If you have a **Bambu X1C**, load a **support filament** for the support/raft interface.  
This greatly improves print quality and makes supports easier to remove.

![Support Filament Example](https://github.com/user-attachments/assets/c23dbaf0-aec6-4661-ba4f-4a3b920222df)

---

## 5. Disable the prime tower
We recommend **un-checking “Enable Prime Tower.”**  
This feature isn’t particularly useful for most prints and wastes both time and filament.

![Prime Tower Setting](https://github.com/user-attachments/assets/5abaf93f-0130-40e2-9c0b-13e2d30c2c01)

---

## 6. Use a brim for better bed adhesion
If your prints aren’t sticking well to the bed, enable a **brim** in the “Build Plate Adhesion” settings.  
This adds a thin outer edge that helps the model grip the bed during the first few layers.  
![Brim Example](https://github.com/user-attachments/assets/6e5f8196-8bdd-462a-a535-0887e02c7f85)  
Problems with adhesion can also come from a dirty build plate, if repeated adhesion issues occur wash the build plate with warm water and a few drops of unscented dish soap, rinse thoroughly, and dry with a lint-free cloth or paper towel before printing.

---

## 7. Infill Recommendations
There are many infill options for different use cases, they can be changed in the Strength tab, under the Sparse Infill setting. The density and type of infill can be changed here.  

- **Grid / Rectilinear (Default)** — Great for general-purpose prints needing balanced strength and speed.  
- **Gyroid** — Strong in all directions and flexible; ideal for functional parts, enclosures, or use with flexible filaments.  
- **Cubic (3D Honeycomb)** — Excellent internal strength with minimal material; good for mechanical parts under load.  
- **Lightning** — Extremely fast and low-density; best for prototypes where strength isn’t as important.

<img width="355" height="310" alt="Infill Setup Bambu" src="https://github.com/user-attachments/assets/e769e71c-af65-4218-a7a6-14ad1ec5d10d" />

