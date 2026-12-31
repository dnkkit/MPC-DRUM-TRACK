Arrange rhythms and fills with your own drum kit, audition transitions and write the arrangement to GRID. This update installs the controller automatically.

[Download MPC-DRUM-TRACK-1.5-Gen2.zip](https://github.com/dnkkit/MPC-DRUM-TRACK/releases/download/v1.5/MPC-DRUM-TRACK-1.5-Gen2.zip) · [Installation and controls](https://github.com/dnkkit/MPC-DRUM-TRACK/blob/main/INSTALL.txt)

## Install on MPC OS 3.11

1. Unzip `MPC-DRUM-TRACK-1.5-Gen2.zip`. Copy only `Pryonix - VST - MPC DRUM TRACK` into `User/VST2 Plugins/` on the internal drive. When updating, replace the whole plugin folder and keep `User/Pryonix DRUM TRACK/` for your collection, comments and pad map.
2. Leave **External Plugin Support** and **Unverified Controller Scripts** enabled in **Preferences > Enhancements**.
3. In an empty project, load MPC DRUM TRACK on a Plugin track. You can install MPC CHORD TRACK at the same time by loading it on a second Plugin track.
4. Close the project **without saving**. Start a new project or open your working project. You can skip opening the editor, transferring notes and restarting the MPC.

Temporary track files now use `User/Pryonix DRUM TRACK/Direct/`. The previous `User/Pryonix DT Direct/` folder is removed on load only if it is empty.

Each time you load the plugin, it replaces `PryonixDTDirect.ini` and `pryonixDTDirect.lua` in `User/MPC Documents/Devices/PryonixDTDirect/` without prompting. Back up any custom edits first.

**WRITE TO TRACK** replaces the entire ARRANGE clip on the selected Plugin track. Try it in a copy of your project. See `INSTALL.txt` in the ZIP for routing and troubleshooting.


## The drummer

All rhythms were performed by a virtual drummer playing a 21-instrument drum kit. The rhythmic references included drum parts generated in ACE Studio under the control of OpenAI Codex, as well as MIDI sequences and audio recordings created by the plugin's author.
