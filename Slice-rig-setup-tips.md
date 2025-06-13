# Collected tips for setting up or resetting a rig


## ****Koehler illumination:****

Properly aligning the condenser on your microscope can improve image quality and make finding and patching cells easier. [Here](https://www.scientifica.uk.com/learning-zone/a-6-step-guide-to-koehler-illumination) is a handy guide from Scientifica. 

__Added tips:__

When focusing the condenser (adjusting its height relative to the recording chamber) you want the best alignment to correspond to the focal plane of the objective where a slice will sit (i.e. you want the best images when you’re finding and patching those sweet, exemplary cells). So, before adjusting the condenser, focus your high-magnification objective on the bottom of the chamber and then move the focus up slightly to account for the thickness of the slice. (Or use a slice harp resting in the chamber if your chamber is squeaky clean and there aren’t specks to focus on). Leave the objective in this position and then adjust the condenser.

Be careful not to raise the condenser too high and bump your recording chamber from below.

You may need to turn down the intensity of your light source for the blades of the iris to appear crisp (step 3 in the link above).

On Elder Rig, the condenser height is adjusted using manual knobs on either side of the condenser arm, underneath the stage. On Big, Little, and New, the condenser arm is motorized and controlled using the Scientifica patch pad wheel normally used to control the microscope focus. To adjust the condenser, toggle the selector switch from position ‘I’ to ‘II’. Once set, make sure to move the switch back to ‘I’ to control your objective focus. It’s easy to forget to do this and move your condenser out of place - NBD, just reset, focus your objective where your slice will be, and adjust the condenser height to match, switch to position ‘I’ this time.

This will probably feel confusing the first time you do it. Ask for help! Travis likes this stuff. You typically won’t need to do this often, but condensers tend to slowly drift downwards and things get bumped. Once you get the hang of it, you can quickly check if your condenser is aligned by closing the field iris diaphragm, seeing that it’s in focus, and then opening the diaphragm back up to make sure all sides exit the FOV at the same time.

## Heater: 
An inline heater lets you warm ACSF to physiological or near physiological temperatures. Small differences in temperatures can have big impacts on [intrinsic](https://pmc.ncbi.nlm.nih.gov/articles/PMC7192487/) and [synaptic](https://pubmed.ncbi.nlm.nih.gov/22198670/) conductances. However, patch clamp experiments at elevated temperature are notoriously more difficult with regard to slice health and recording stability. The merits of when to go for it are fun to debate but out of scope here.

To help yourself out, you should limit the length of tubing between the heater and your slice chamber. Longer tubing means more heat loss, which therefore means the heater needs to reach higher temperatures to maintain the target temperature of the bath. Oxygen and CO2 solubilities in aqueous solutions are inversely proportional to temperature. Elevated temperatures can therefore effectively undo the carbogen bubbling of your ACSF (hypoxia and less effective pH buffering) and cause bubbles that could impede solution flow and in the worst case disrupt your recording. Small differences can have big effects here (think global warming and dying ponds). Tip the scales in your favor, make the heater’s job easy, shorten the tubing!

_Heater install notes_: Scientifica heaters are controlled with LinLab software and interface with the computer via a Scientifica control rack. On Elder Rig, the drivers for this rack had to be manually installed. [Here](https://www.scientifica.uk.com/products/scientifica-linlab-2) is a link to download LinLab and the driver setup package should they be needed in the future. _Further note_: Elder rig must run version 3 of LinLab as it has a newer control box for the manipulators that is not compatible with earlier versions.