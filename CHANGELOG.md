# Changelog

## 0.3.5-beta - 2027-01-01

### Changed

- Show the exact frame of films in “Source”, with no wait when stepping back and forward
- Show up to 20 projects in “File” → “Open recent”, a list that opens at the side
- Move the playhead by 10 frames instead of a second with Shift and an arrow
- Count the tempo of fast music correctly and make the shots laid on it shorter
- Show five small icon buttons on the “Arrangement” card instead of the big ones
- Add more moments with Z inside a marked range in “Source”; Z on the star of a moment removes it
- Make the buttons of the files in the list smaller, the same as those of the sequences

### Added

- Add a scale to the “Source” bar: a time ruler, mouse wheel zoom and a slider of the visible part
- Clear the list of recent projects
- Play faster in “Source”: 2×, 4× and 8×, with the F and D keys or a button
- Preview, remove and mark the best moments of all the films on one board
- Lay only the best moments on the music
- Move a moment by its star on the bar or with Alt and an arrow
- Remove all the moments of the project at once
- Give a file a name of its own in the project with the pencil or F2; the file on the disk stays as it is
- Play a moment in the “Choose a moment” window
- Choose the beats in “Lay the moments on the music”: as found, twice as dense or half as dense
- Add flipping a clip horizontally and vertically: buttons in “Properties”, the clip menu, Shift+H and Shift+V

### Removed

- Remove the list of recent projects from the files panel

### Fixed

- Fix “Source” showing one earlier frame again and again when stepping frame by frame
- Keep the frame on the screen when pausing and resuming in “Source”
- Fix “Source” playback that could stand still for 3 seconds at the start
- Fix films recorded with an upright phone lying squeezed on their side in the sequence preview
- Fix the buttons under “Source” lying on each other when a range was set
- Fix “Show in the “Source” preview” in the menu of a file, which did nothing
- Fix black frames and missing shots when many short shots came from long films
- Fix the window waiting for the program while many moments were looked at at once

## 0.3.4-beta - 2026-12-26

### Changed

- Put the strongest movement near a marked moment on the beat when laying moments on the music

### Added

- Find the calm, rising and strong parts of the song when laying moments, and let you change them
- Pin shots laid on the music so that “Arrange again” changes only the others
- Change one shot to another moment, at random or from thumbnails
- Keep every arrangement as a version you can return to with the arrows in “Properties”

## 0.3.3-beta - 2026-12-25

### Changed

- Play a film the window cannot decode straight from the file at full size in “Full” when the computer keeps up
- Measure whether the graphics card or the processor gives the paused picture sooner and use the faster way
- Draw the waveform on the timeline while the file is still being read
- Make thumbnails of films longer than 4 minutes from single frames instead of reading the whole file
- Hide “Preview N%” once the film can be played at every place
- Leave the preview copy in pieces instead of joining them into one file, so it is ready sooner
- Show the film at its full size in “Source” when it is paused in “Full” quality

### Added

- Add moments worth showing: mark them with Z in “Source” and the program lays them with sound on the beats of the music
- Restore the default settings or reset the whole program in “Options”
- Add “Smooth slow motion”: the export draws frames in between, so a slowed-down clip does not stutter
- Add preview copies only for the parts of a film in use, in “Options”
- Add encoding on AMD and Intel graphics cards – a first attempt, not yet checked on such a computer
- Add a choice of the waveform look in “Options”: bars or classic, mirrored or from the bottom
- Add timeline settings: following the playhead and putting it back where it started after a stop

### Fixed

- Fix the double focus frame in the “File name” field of the export
- Fix the “Cut off %” fields, which were squeezed and did not show their numbers

## 0.3.2-beta - 2026-12-24

### Changed

- Show the track volume in decibels
- Show decibels beside the clip volume and in the clip name on the timeline

### Added

- Add a volume line on audio clips: drag it to change the volume, Ctrl + click to set a keyframe
- Add “Turn the music down under speech”: music goes lower where speech sounds on another track
- Add “Automatic mix”: speech gets an even loudness, music is quieter and goes lower under speech
- Add “Cut to the beat”: selected files and music become a sequence with shots changing on the beats
- Add keyframes for the crop and the colours of a clip, in the preview and in the export
- Add “Check the film”: a list of gaps, black and still frames, missing files, caption slips and loudness
- Add a timeline check before every export (turned on in the “Check the film” window)
- Add the “What the timeline shows” menu: thumbnails, waveform, volume line, names, beats and markers
- Add “Minimise all tracks” and “Expand all tracks”

### Fixed

- Fix exports from AVI, FLV and TS files: a clip no longer starts at the wrong place or without a picture

## 0.3.1-beta - 2026-12-24

### Changed

- Keep “Properties” open beside the monitors in the “Cutting” layout
- Keep a selected clip selected after a cut, so the next cut leaves the other tracks alone
- Number the steps of the introduction and show the name and text of an animation step above the picture
- Explain in the “Cache” step that the cache takes up disk space and how to free it
- Rename the “Start s” field to “Place on timeline”
- Add icons to the “Before” and “After” cut buttons

### Added

- Add “Snap to the beats” to the timeline bar: clips, cuts and the playhead go to the beats of the music
- Add “Find the beats” to the menu of an audio clip on the timeline
- Add keyframes for the rotation and the width of the picture
- Add a notifications panel under the bell: it keeps the program's messages and shows what is running
- Add the “Dark navy” skin
- Add seven blend modes, among them “Difference” and “Hard light”
- Add tabs about disk space, cutting to the beat and animating the picture to the introduction

### Fixed

- Put a dropped file where it was dropped when “Overwrite” is on, not at the end
- Turn the “Blending” list off when there is no other picture under the clip
- Make the key in tooltips readable
- Keep one-letter words off the end of a tooltip line
- Make the gap under the “Edit / Export” switch match the gap between the panels

## 0.3.0-beta - 2026-12-23

### Changed

- Give the program a new look: new colours, icons and typeface, and one way of marking what is chosen
- Play MKV files from the original at once, without a copy, when the card decodes the codec
- Skip the preview copy of HEVC and AV1 in MP4 when the window decodes the film on the card
- Let more files be added while an export runs; the export page is no longer locked
- Take the system language on the first start: Polish on a Polish system, English otherwise
- Move the estimate of the export: “Expected size” is now below the preview
- Show each version in its own box on the “What changed” list

### Added

- Add an introduction at the first start: language, needed files, a place for the cache and animations on how to begin
- Add a choice of the file's sound track: one track or all together (menu of a working file)
- Add MP4 export in HEVC and AV1; H.264 stays the default codec
- Add the export settings “Picture quality” and “Speed”
- Add the export queue: the settings of each file and removing single files from the queue
- Add the “Transcript” tab: search a file for words and build the sequence from chosen lines
- Add multicam: match recordings by their sound and switch cameras with keys 1–9
- Add beat detection for music: beat marks on the clip and snapping to them
- Add a description of working files (scene, take, good take, note) that the search looks through
- Add “Find missing files” for files of a project that were moved elsewhere
- Add seven skins of the program, from graphite and black to neon (“Options” → “Appearance”)
- Show a message after linking and unlinking picture and sound
- Add “Accessibility” to “Options”: colours of clips and markers for seven kinds of colour vision
- Add the interface scale and the text size (“Options” → “Accessibility”)
- Add two palettes of clip colours, “Calm” and “High contrast” (“Options” → “Appearance”)
- Add flags next to the languages in the language list
- Add a “Major release” badge to versions that open a new line of the program (e.g. 0.2.0)
- Add “Montage to Premiere” on the export page: a folder with the sequence and its captions to go on with

### Fixed

- Fix the long wait for the folder window when the last folder is on a sleeping or disconnected drive

## 0.2.1-beta - 2026-12-20

### Changed

- Speed up preview copies of long films: the copy's sound is made in the background, not at the very end

### Fixed

- Stop the hidden “Source” preview from decoding the film after the sequence stops playing

## 0.2.0-beta - 2026-12-19

### Changed

- Rebuild the export page: the sequences, the settings and the preview are visible at the same time
- Ask about a missing FFmpeg in a window, like the update question, not only in the bar at the top
- Turn the frame width and height into numbers you can drag, like Position
- Replace the safe zones list with a switch and app icons, shown only for a 9:16 frame
- Set the default cache limit to 20 GB; a chosen “No limit” stays as it is

### Added

- Add a note on what happens over the cache limit and a warning when open files alone exceed it
- Add export of several ticked sequences at once, each with its own { } range
- Add a preview of the sequence and a summary of the source and the output file to the export page

### Fixed

- Fix the preview picture jumping after a click on another tab or option

## 0.1.12-beta - 2026-12-19

### Changed

- Play the original at “1/2” and “1/4” preview quality when the graphics card keeps up, and make a copy only when needed
- Measure the loudness of long files in seconds instead of minutes

### Added

- Add a limiter to the preview and export that keeps loud moments from distorting
- Add a hint with an Even out button when the clip being played is very quiet

### Fixed

- Fix Even out loudness turning quiet clips up too little; it now goes up to 400%
- Fix decoding of preview copies on the graphics card, which always fell back to the processor
- Fix a file being read twice when the preview asks for its copy

## 0.1.11-beta - 2026-12-17

### Changed

- Set the default preview volume to 100% instead of 80% (the export is not affected)
- Make preview copies of long files in 2-second pieces so the picture comes sooner after a jump
- Start playing a file without a preview copy at once by preparing the next frames in advance
- Speed up “Select all” and moving many clips at once
- Make timeline thumbnails wait so they don’t slow down preview copies
- Save projects and settings so that a crash or power cut never leaves an empty or cut-off file
- Stop ffmpeg and speech recognition together with the program, also after a crash

### Added

- Show and play files the window can’t decode (e.g. HEVC in MKV) at once, without waiting for a copy
- Let the “Source” preview show, play and mark a range in a file that has no copy yet
- Measure decoding and use the faster way – graphics card or processor – for preview copies

### Fixed

- Fix English messages about adding files to point to the “Add files” button

## 0.1.10-beta - 2026-12-16

### Changed

- At “Full” quality without encoding on the graphics card, play from the preview copy and show full resolution when paused
- Make full-quality copies in the background without holding up preview copies of other files

### Fixed

- Fix the order of preview copies: the file on screen goes first and the next one no longer waits for the previous one

## 0.1.9-beta - 2026-12-15

### Changed

- Make preview copies of long files the window can’t play (e.g. HEVC, MKV) in pieces from the cursor, playable at once
- Speed up drawing the audio waveform on the timeline

### Added

- Show a still frame from the file where the preview copy isn’t ready, so cuts can be set right after adding a file
- Add a list of speech recognition downloads with sizes, so both models can be downloaded at once and switched freely

### Fixed

- Fix new files waiting for the previous file’s copy on computers with fewer than 12 threads
- Fix full-quality copies going on after the file was removed or the quality changed

## 0.1.8-beta - 2026-12-13

### Changed

- Make the full-quality copy after the preview copy so long files show a picture sooner
- Make the track volume slider stop at 100% and move by 1% with the arrow keys

### Added

- Add loading captions from .txt and .sub files (MicroDVD, MPL2, TMPlayer, SRT)
- Add an estimated file size for automatic bitrate on the “Export” page
- Add the note “1/2 for now, full copy N%” next to the preview quality list

### Fixed

- Fix the picture stopping at cuts in the preview
- Fix stuttering after a jump in videos with far-apart keyframes
- Fix reading MP4 files with a damaged structure so they play at once without a copy
- Fix 5.1 sound playing about 8 dB quieter in the preview than in the export
- Fix pictures from image files jumping instead of following the frame while dragged
- Fix overlapping labels in the “Captions” tab

## 0.1.7-beta - 2026-12-10

### Changed

- Turn off “Blending” for clips on the lowest video track, which have no picture beneath them

### Fixed

- Fix the blurry preview when the picture is shown smaller than its size
- Fix the green background of the “Drop to add” field
- Fix “Speech recognition” showing “Second language” before that option is checked

## 0.1.6-beta - 2026-12-09

### Changed

- Show “Checking…” as soon as “Look for updates” is clicked

### Added

- Add variable clip speed set with keyframes (the “Speed %” row, K key)
- Add the Multiply, Screen and Overlay blend modes
- Add “Remove silence…” to the “Edit” menu with a list of silent parts to remove
- Add marker names and a “Copy chapters” button for video descriptions
- Add TikTok, Reels and Shorts safe zones to the 9:16 preview
- Remember the size, position and maximized state of the window
- Check free space before moving the cache to another drive

### Removed

- Remove the “Versions” choice from “Updates”

## 0.1.5-beta - 2026-12-09

### Added

- Add a choice of cache folder (“Options” → “Cache” → “Change folder”)

### Fixed

- Fix the list of changes not following the language of the program

## 0.1.4-beta - 2026-12-09

### Added

- Ask whether to download a new version at startup and show what changed

### Fixed

- Fix “Look for updates” not always showing a result

## 0.1.3-beta - 2026-12-08

### Added

- Add a list of changes (“Options” → “Updates”)
- Ask to restart after a new version is downloaded

## 0.1.2-beta - 2026-12-07

### Added

- Download FFmpeg automatically when it is missing

## 0.1.1-beta - 2026-12-07

### Added

- Check for new versions and update automatically

## 0.1.0-beta - 2026-12-07

_First beta release._

### Added

- Add selecting, copying and pasting several keyframes at once
- Add a caption style with a background behind the spoken word
- Add track lock, freeze frame and custom keyboard shortcuts
