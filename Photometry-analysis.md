A python notebook containing code for processing and analyzing data captured with the RWD system is [here](https://github.com/KravitzLab/KreedLabWiki/blob/main/PythonNotebooks/Photometry_processing.ipynb)!

## Photometry pre-processing is a multi-step process that aims to remove motion artifacts from the fluorescent signal.  The steps include:
### Importing a .csv file containing your raw data<br>
![image](https://github.com/KravitzLab/KreedLabWiki/assets/16770585/ac32bbde-da3d-429b-9745-9ebf56e0c252)

### Fit an exponential curve to the isosbestic and fluorescence signals, to be used for subtracting out the bleaching trend<br>
![image](https://github.com/KravitzLab/KreedLabWiki/assets/16770585/e82a9199-7259-4d7f-be30-d87f4e9df4f4)

### Subtract this fitted curve from the fluorescent and UV traces
![image](https://github.com/KravitzLab/KreedLabWiki/assets/16770585/5aa8bc7c-eb68-4e60-8a9b-1cb78a7aa7a6)

### Scaling the isosbestic and fluorescent signals to the same range, using a linear regression. Note how the values close to zero drive this scaling operation. <br>
![image](https://github.com/KravitzLab/KreedLabWiki/assets/16770585/65863db4-1824-4ecf-9ee2-590f51e22a96)


### Subtract the scaled isosbestic from the fluorescence trace<br>
![image](https://github.com/KravitzLab/KreedLabWiki/assets/16770585/c7b4bc4b-f226-416a-9aef-0e3decc32758)


### Bandpass filter the signal to remove high and low frequency fluctuations (depending on your experimental goals this may not be desired)<br>
![image](https://github.com/KravitzLab/KreedLabWiki/assets/16770585/fa6f9829-de88-4b47-bfda-5b36fe279843)
 
### After this, events of interest can be identified and peri-event traces can be made.  Depending on the experimental design different approaches will be needed to define events. 
![image](https://github.com/KravitzLab/KreedLabWiki/assets/16770585/6b9c0838-5b8e-42e5-b500-ac93fdde6d93)

