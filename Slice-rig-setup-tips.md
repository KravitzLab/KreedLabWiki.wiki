# Collected tips for setting up or resetting a rig

## Clampex software setup:
[Official documentation on setting up Clampex](https://www.moleculardevices.com/sites/default/files/en/assets/user-guide/dd/cns/setting-up-clampex-for-data-acquisition.pdf)

[pClamp download page](https://support.moleculardevices.com/s/article/Axon-pCLAMP-11-Electrophysiology-Data-Acquisition-Analysis-Software-Download-Page)

[Multiclamp Commander download page](https://support.moleculardevices.com/s/article/Axon-MultiClamp-700B-Commander-Download-page)

__Added notes__: 

New computers require individuals to login with WashU credentials. This creates some wrinkles. (Unique to Elder rig until new computers are needed elsewhere). 

* Installing/updating software will likely require admin access. Requesting admin access will require the “Device name” and “Full device name”. You can find these by opening a File Explorer window, right clicking on “This PC”, clicking Properties and looking under “Device specifications”. Provide this info to IT with your WashU ID to obtain admin access.

* [pClamp wasn’t designed with multiple users in mind](https://support.moleculardevices.com/s/article/pCLAMP-Problems-setting-up-Clampex-with-multiple-users-in-Windows-XP). As a result, we need to give all users modify access to a couple of folders that would normally only be available to admins and/or the user who initially installed the software. You will need admin access to do this. The folders are:

    C:\Program Files (x86)\Molecular Devices\pClampX [where X is the pClamp version]
 
    C:\ProgramData\Molecular Devices\pClamp.

For each folder, right click and choose Properties. Under Security, select the Users Group, and make sure Full Control is checked.
ProgramData is, by default, a hidden folder. To find it open your C: drive (or whatever drive pClamp is installed on) with File Explorer. Click the View tab at the top of the window and select Hidden items. Secrets revealed.

## ****Koehler illumination:****

Properly aligning the condenser on your microscope can improve image quality and make finding and patching cells easier. [Here](https://www.scientifica.uk.com/learning-zone/a-6-step-guide-to-koehler-illumination) is a handy guide from Scientifica. 

__Added tips:__

When focusing the condenser (adjusting its height relative to the recording chamber) you want the best alignment to correspond to the focal plane of the objective where a slice will sit (i.e. you want the best images when you’re finding and patching those sweet, exemplary cells). So, before adjusting the condenser, focus your 40x objective on the bottom of the chamber and then move the focus up slightly to account for the thickness of the slice. (Or use a slice harp resting in the chamber if your chamber is squeaky clean and there aren’t specks to focus on). Leave the objective in this position and then adjust the condenser.

Be careful not to raise the condenser too high and bump your recording chamber from below.

You may need to turn down the intensity of your light source for the blades of the iris to appear crisp (step 3 in the link above).

On Elder Rig, the condenser height is adjusted using manual knobs on either side of the condenser arm, underneath the stage. On Big, Little, and New, the condenser arm is motorized and controlled using the Scientifica patch pad wheel normally used to control the microscope focus. To adjust the condenser, toggle the selector switch from position ‘I’ to ‘II’. Once set, make sure to move the switch back to ‘I’ to control your objective focus. It’s easy to forget to do this and move your condenser out of place - NBD, just reset, focus your objective where your slice will be, and adjust the condenser height to match, switch to position ‘I’ this time.

This will probably feel confusing the first time you do it. Ask for help! Travis likes this stuff. You typically won’t need to do this often, but condensers tend to slowly drift downwards and things get bumped. Once you get the hang of it, you can quickly check if your condenser is aligned by closing the field iris diaphragm, seeing that it’s in focus, and then opening the diaphragm back up to make sure all sides exit the FOV at the same time.

## Pressure control:
If you suspect you are losing pressure through the electrode holder, take it off of the headstage and submerge it in a clean beaker of milliQ water. Use your syringe to apply positive pressure. You may need to gently break the tip of the pipette to see bubbles expelled. You should only see bubbles from the pipette tip. Look closely where the glass pipette is inserted into the holder, where the tubing connects, and near the ground pin. If you see bubbles here or elsewhere, you’ve got some replacing to do.

The red rubber gaskets in the front wear out most rapidly with repeated pipette replacement. It’s easy to pop a new one in. Just make sure it’s the right inner diameter for your pipette glass. 

You will more rarely need to replace the clear(ish) gasket that holds the silver wire in place against the gold ground pin at the back of the electrode holder. This is provided from Molecular Devices as longer tubing which needs to be cut. Use a razor to make a nice, straight cut so that the rubber is flush with each side of the holder. Cutting the right length takes a little practice. It’s more than you think, but not too much (add picture).

The tubing from your pressure control syringe to the holder may occasionally need to be replaced. Again, make careful, straight cuts of the tubing for best results. This tubing is usually fastened to the headstage or the stage with tape or a clamp to isolate the pipette holder from your movements. Remember to replace these fasteners. 


## Heater: 
An inline heater lets you warm ACSF to physiological or near physiological temperatures. Small differences in temperatures can have big impacts on [intrinsic](https://pmc.ncbi.nlm.nih.gov/articles/PMC7192487/) and [synaptic](https://pubmed.ncbi.nlm.nih.gov/22198670/) conductances. However, patch clamp experiments at elevated temperature are notoriously more difficult with regard to slice health and recording stability. The merits of when to go for it are fun to debate but out of scope here.

To help yourself out, you should limit the length of tubing between the heater and your slice chamber. Longer tubing means more heat loss, which therefore means the heater needs to reach higher temperatures to maintain the target temperature of the bath. Oxygen and CO2 solubilities in aqueous solutions are inversely proportional to temperature. Elevated temperatures can therefore effectively undo the carbogen bubbling of your ACSF (hypoxia and less effective pH buffering) and cause bubbles that could impede solution flow and in the worst case disrupt your recording. Small differences can have big effects here (think global warming and dying ponds). Tip the scales in your favor, make the heater’s job easy, shorten the tubing!

_Heater install notes_: Scientifica heaters are controlled with LinLab software and interface with the computer via a Scientifica control rack. On Elder Rig, the drivers for this rack had to be manually installed. [Here](https://www.scientifica.uk.com/products/scientifica-linlab-2) is a link to download LinLab and the driver setup package should they be needed in the future. _Further note_: Elder rig must run version 3 of LinLab as it has a newer control box for the manipulators that is not compatible with earlier versions.Clampex software setup:
[Official documentation on setting up Clampex](https://www.moleculardevices.com/sites/default/files/en/assets/user-guide/dd/cns/setting-up-clampex-for-data-acquisition.pdf)
[pClamp download page](https://support.moleculardevices.com/s/article/Axon-pCLAMP-11-Electrophysiology-Data-Acquisition-Analysis-Software-Download-Page)
[Multiclamp Commander download page](https://support.moleculardevices.com/s/article/Axon-MultiClamp-700B-Commander-Download-page)

Added notes: 

New computers require individuals to login with WashU credentials. This currently only applies to Elder rig, but creates some wrinkles. 

Installing/updating software will likely require admin access. Requesting admin access will require the “Device name” and “Full device name”. You can find these by opening a File Explorer window, right clicking on “This PC”, clicking Properties and looking under “Device specifications”. Provide this info to IT with your WashU ID to obtain admin access.

[pClamp wasn’t designed with multiple users in mind](https://support.moleculardevices.com/s/article/pCLAMP-Problems-setting-up-Clampex-with-multiple-users-in-Windows-XP). As a result, we need to give all users access to a couple of folders that would normally only be available to admins or the user who initially installed the software. You will need admin access to do this. The folders are C:\Program Files (x86)\Molecular Devices\pClampX [where X is the pClamp version] and C:\ProgramData\Molecular Devices\pClamp.

For each folder, right click and choose Properties. Under Security, select the Users Group, and make sure Full Control is checked.

ProgramData is, by default, a hidden folder. To find it open your C: drive (or whatever drive pClamp is installed on) with File Explorer. Click the View tab at the top of the window and select Hidden items. Secrets revealed.