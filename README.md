# MPC DRUM TRACK 1.5

[Download MPC-DRUM-TRACK-1.5-Gen2.zip](https://github.com/dnkkit/MPC-DRUM-TRACK/releases/download/v1.5/MPC-DRUM-TRACK-1.5-Gen2.zip) · [Installation](INSTALL.txt)

Build a drum part on a standalone MPC using your own kit. Mark the kick hits that follow your bass line, choose Hi-Hat or Ride and turn the encoder to audition rhythms. Select a rhythm and a fill together to hear the transition as you adjust their boundaries.

![MPC DRUM TRACK 1.5 showing an eight-bar arrangement with Verse Riff selected and six kick hits highlighted.](RHYTHMS.png)

## Installation and first launch

MPC DRUM TRACK is free for standalone MPC Gen 2 (ARM64) running MPC OS 3.11. It works offline. See [INSTALL.txt](INSTALL.txt) for the full setup and troubleshooting guide.

1. Copy only `Pryonix - VST - MPC DRUM TRACK` into `User/VST2 Plugins/` on the internal drive. On updates, replace the whole plugin folder. Keep `User/Pryonix DRUM TRACK/` for your collection, comments and pad map.
2. In **Preferences > Enhancements**, make sure **External Plugin Support** and **Unverified Controller Scripts** are on. Leave them on.
3. In an empty project, load MPC DRUM TRACK on a Plugin track. If you are also installing MPC CHORD TRACK, load it on a second Plugin track in the same project.
4. Close the setup project **without saving**. Start a new project or open your working project. You can skip opening the editor, transferring notes and restarting the MPC.

Temporary track files now use `User/Pryonix DRUM TRACK/Direct/`. The previous `User/Pryonix DT Direct/` folder is removed on load only if it is empty.

Each time you load the plugin, it automatically writes `PryonixDTDirect.ini` and `pryonixDTDirect.lua` to `User/MPC Documents/Devices/PryonixDTDirect/`. This overwrites any edits to those two files without prompting. Back up custom edits before you load the plugin.

The first time you save a favourite in **MY COLLECTION**, the plugin creates `MyCollection.dat` in `User/Pryonix DRUM TRACK/`.

## Hear your first rhythm

1. In ARRANGE, load MPC DRUM TRACK on an empty Plugin track. Choose **DT PREVIEW** as its MIDI input. Set **Monitor** to **Merge** and use **SEND TO** to choose your Drum track.
2. Tap **MIDI MAPPING** and tap an instrument name to check the kit.
3. Position the cursor, tap **ADD** and open **RHYTHMS**. Tap **RHYTHM** and turn the encoder to browse. Press the encoder to loop the selection. Press again to stop.
4. Open **FILLS** to choose a fill. Select the rhythm and fill together to hear the transition.

## Find a pattern

Try any rhythm or fill in any sequence meter. In 3/4 or 6/8, mark the kick hits you want and listen to how the groove lands at the bar line. Tap **T** for triplets and steady shuffle. Leave Hi-Hat and Ride unselected to search the whole kit. **1/16** also includes faster 32nd-note figures.

**POOL** holds the patterns used in the current arrangement. **MY COLLECTION** keeps your favourites and comments across projects. Tap **HELP** for the illustrated guide.

## Set an edge on an eighth note

Select one part and tap **EDIT START** or **EDIT END**. A thin inner outline appears on the active button when the edge falls exactly on an eighth note. The orange pointer on the ruler marks the same position. Move one step off the grid and both disappear. Each step moves the edge by four ticks.

**WRITE TO TRACK replaces the entire ARRANGE clip on the selected Plugin track**, including events outside the loop. Try it in a copy of your project first.

## The drummer

All rhythms were performed by a virtual drummer playing a 21-instrument drum kit. The rhythmic references included drum parts generated in ACE Studio under the control of OpenAI Codex, as well as MIDI sequences and audio recordings created by the plugin's author.

## License

You can use the patterns in your music, including commercial recordings. See the [Pryonix license](LICENSE.txt) and [third-party notices](THIRD-PARTY-NOTICES.txt).
