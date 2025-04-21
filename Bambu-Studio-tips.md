[Bambu Studio](https://bambulab.com/en/download/studio) is the slicing software to prepare 3D designs (STL or 3MF files) for printing on the Bambu brand 3D printers (P1S, X1C, HD2). Some tips we've found helpful are listed below:

## Try the default settings first.
The defaults in Bambu studio often really work well!  Only change something when you have a specific reason to do so.

## Think about the ideal orientation for printing your part.  
The print will grow vertically as it prints, so rotate and position the part in the way that minimized overhangs or parts that will be difficult to print in this orientation.  
![image](https://github.com/user-attachments/assets/678c47c9-749c-4096-b350-c81fe1722777)

## Use minimal supports.  
Supports take a long time to print and can be hard to remove.  So you want to minimize them as much as possible.  We usually manually "paint" supports on manually as the auto-support generations tends to over do it.  To manually paint support, click the "Support Painting" tool.  There are a lot of options but generally using the "fill tool" only on overhangs works well:  
![image](https://github.com/user-attachments/assets/4cdb1483-91e0-4d4e-89d5-ac44d14b64e9)

Then click on every surface you want to support (blue below).  A good rule of thumb is to support surfaces with >10 degree angles.  So if you have a 45 degree incline there's no need to support it!  
![image](https://github.com/user-attachments/assets/77abb864-9229-456e-9a28-edf527647e1b)

## Use support filament for the support/raft interface. 
This is only an option on the X1C (not the P1S) but it makes the supports much easier to remove if you have support filament loaded up.  
![image](https://github.com/user-attachments/assets/c23dbaf0-aec6-4661-ba4f-4a3b920222df)

## Un-click "enable" for prime tower. 
We've not found this useful and it takes time and filament to print  
![image](https://github.com/user-attachments/assets/5abaf93f-0130-40e2-9c0b-13e2d30c2c01)


## Use a "brim" if you're having trouble with bed adhesion where your prints aren't sticking well to the bed.  
![image](https://github.com/user-attachments/assets/6e5f8196-8bdd-462a-a535-0887e02c7f85)
