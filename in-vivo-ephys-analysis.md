# Currently still editing this page...
# Using Plexon OffLine Sorter for spike sorting
Before analyzing the data using NeuroExplorer, we need to use Plexon OffLine sorter to spike sort raw data. Make sure to always store another copy of the raw data somewhere else (e.g., Box Drive) just in case.
## [OffLine Sorter Manual](https://plexon.com/wp-content/uploads/2020/01/Offline-Sorter-v4-User-Guide.pdf)
### Data pre-processing
If you have a really long recording where you've done different manipulations at different timepoints, it's better to break the file into chunks. 

To open a recorded file, click "File > Open":

<img width="240" alt="Screenshot 2024-04-02 at 17 01 09" src="https://github.com/KravitzLab/KreedLabWiki/assets/59930030/277e3329-1e65-4c4d-b96d-34f7e4cad76a">

If the file size is really large, it might take a bit for the file to load. Once loaded, go to "Tools > Interval Selection":

<img width="391" alt="Screenshot 2024-04-02 at 17 04 12" src="https://github.com/KravitzLab/KreedLabWiki/assets/59930030/e244d442-0a4f-445c-ab5a-e55b8b1375a3">

There are many options here for how you want to break the file. Once you select the one that suits your need, the next step is to delete pre-selected unit by right clicking on the unit and hit "Delete All Units". Repeat for all channels.

![Screenshot 2024-04-05 at 11 27 00](https://github.com/KravitzLab/KreedLabWiki/assets/59930030/2d66f116-04dc-4085-a9a0-ab75648a127c)

Now, to invalidate waveforms that are artifacts across all channels, go to "Tools > Invalidate Cross-Channel Artifacts":

![Screenshot 2024-04-05 at 11 31 17](https://github.com/KravitzLab/KreedLabWiki/assets/59930030/bed52bb5-1922-444a-b723-8e8bae2cbd82)

Following Lex's protocol, keep the "40 ticks" and "30%", then click "OK":

![Screenshot 2024-04-05 at 11 32 35](https://github.com/KravitzLab/KreedLabWiki/assets/59930030/a7ac2635-0a8f-44bd-93a7-cb480f2e8e3e)

Then a window asking if you want to invalidate the artifacts will pop up. Say yes, and the program will start to do its thing and the process may take a while:

![Screenshot 2024-04-05 at 11 34 22](https://github.com/KravitzLab/KreedLabWiki/assets/59930030/3f704391-0793-4b6b-af4b-d988673eef03)

Once the process has completed, go through each channel and invalidate waveforms that looks non-physiological (e.g., flattened top/bottom like the one circled in the figure below). Click "Invalidate Wfs" for all artifacts like that that didn't get picked up by the program. 

![Screenshot 2024-04-05 at 11 49 57](https://github.com/KravitzLab/KreedLabWiki/assets/59930030/c8dfb05e-958d-4233-8923-41c7d67cd269)

Once the artifacts are invalidated, re-calculate PCA for each channel by going to "Tools > Recalculate the Principal Components":

![Screenshot 2024-04-09 at 13 22 44](https://github.com/KravitzLab/KreedLabWiki/assets/59930030/bbeca71b-d2bf-4dfb-b9a8-169546957b8c)

When the window pops up, use the following setting and make sure to click "Apply" then "OK" to make sure the settings are saved:

![Screenshot 2024-04-09 at 13 24 46](https://github.com/KravitzLab/KreedLabWiki/assets/59930030/c30c04fb-0feb-47e1-b92d-c7eccac57537)



# Using NeuroExplorer
## [NeuroExplorer Manual](https://plexon.com/wp-content/uploads/2017/06/NeuroExplorer-v5-Manual.pdf)
