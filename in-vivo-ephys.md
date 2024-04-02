# LFP Recording
## [OmniPlex Manual](https://plexon.com/wp-content/uploads/2020/01/Offline-Sorter-v4-User-Guide.pdf)
## Recording laser stimulation times as a digital event

Plug in one of the BNC cables to TRIG+ port of the laser control pad so that the start of the laser stimulation times will be recorded under one of the events- 

<img width="529" alt="Screenshot 2024-04-02 at 16 29 10" src="https://github.com/KravitzLab/KreedLabWiki/assets/59930030/d0135c7b-def1-4f55-a5c1-7561314c3228">

To monitor the signals in real time while recording with "PlexControl", go to the "SPK - Activity" window and scroll down until you see the ones that begin with "EVT"; they should show up there.

When recording is done, close off PlexControl first before exiting OmniPlex Server.

# Using Plexon OffLine Sorter for spike sorting
Before analyzing the data using NeuroExplorer, we need to use Plexon OffLine sorter to spike sort raw data. Make sure to always store another copy of the raw data somewhere else (e.g., Box Drive) just in case.
## [OffLine Sorter Manual](https://plexon.com/wp-content/uploads/2020/01/Offline-Sorter-v4-User-Guide.pdf)
### Data pre-processing
If you have a really long recording where you've done different manipulations at different timepoints, it's better to break the file into chunks. 

To open a recorded file, click "File > Open":

<img width="240" alt="Screenshot 2024-04-02 at 17 01 09" src="https://github.com/KravitzLab/KreedLabWiki/assets/59930030/277e3329-1e65-4c4d-b96d-34f7e4cad76a">

If the file size is really large, it might take a bit for the file to load. Once loaded, go to "Tools > Interval Selection":

<img width="391" alt="Screenshot 2024-04-02 at 17 04 12" src="https://github.com/KravitzLab/KreedLabWiki/assets/59930030/e244d442-0a4f-445c-ab5a-e55b8b1375a3">

There are many options here for how you want to break the file. 


