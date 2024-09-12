## [OfflineSorter Manual](https://plexon.com/wp-content/uploads/2020/01/Offline-Sorter-v4-User-Guide.pdf)
## [OmniPlex Manual](https://plexon.com/wp-content/uploads/2020/01/OmniPlex-User-Guide.pdf)
## Setting up recording parameters
Open OmniPlex Server and PlexControl and click "start data".
Go to "SPKC-Continuous" and double click on the channel you'd like to change the threshold for detecting spikes for. Go through all channels and change the threshold as needed.

## Recording laser stimulation times as a digital event

Plug in one of the BNC cables to TRIG+ port of the laser control pad so that the start of the laser stimulation times will be recorded under one of the events- 

<img width="529" alt="Screenshot 2024-04-02 at 16 29 10" src="https://github.com/KravitzLab/KreedLabWiki/assets/59930030/d0135c7b-def1-4f55-a5c1-7561314c3228">

To monitor the signals in real time while recording with "PlexControl", go to the "SPK - Activity" window and scroll down until you see the ones that begin with "EVT"; they should show up there.

When recording is done, close off PlexControl first before exiting OmniPlex Server.
