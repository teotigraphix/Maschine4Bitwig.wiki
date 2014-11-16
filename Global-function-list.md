**NOTE: THIS PAGE IS OUTDATED AND WILL BE DELETED SEE;**

https://github.com/teotigraphix/Maschine4Bitwig/wiki/General-Function-Definitions

# Shift Assignments

Since the **Shift** button on Maschine is low level and not accessible to send/receive external MIDI events, all [`SHIFT`] references below correspond to the following;

* Studio = [`ENTER`]
* MK2 = [`ENTER`]
* MikroMK2 = [`MAIN`]

# Navigation Controls

## Tracks

Select tracks in Arranger Play View (PADE_MODE). Up/Down scroll through tracks.

* Studio = [`C/G`]
* MK2 = [`C/G`]
* MikroMK2 = [`C/G`]

Select tracks.

* Studio [`<`] or [`>`] Function arrows under JogWheel 
* MK2 [`<`] or [`>`] Step arrows
* MikroMK2 [`<`] or [`>`] Step arrows

# Play View Controls ([PAD_MODE])

Octave Up/Down.

* Studio = [`SHIFT + C/G`]
* MK2 = [`SHIFT + C/G`]
* MikroMK2 = [N/A] *Not implemented**

# Mode Controls

Allows the 16 pads to be used in selecting the current mode.
* The current mode's pad is blue and has a '>' in front of the bank name.

* Studio [`NAVIGATE press`]
* MK2 [`NAVIGATE press`]
* MikroMK2 [`NAVIGATE press`]

- 16 new Modes by pressing [Navigate] and hold, select the Pad to select the mode;
Modes
- **Device** - Uses the 8 encoders for parameter values.
- **Track** - Adjust the selected Track Volume, Pane, CrossFader.
- **Volume** - Adjust the current bank's 8 track volumes.
- **Pan** -  Adjust the current bank's 8 track pans.
- **Send 1** -  Adjust the current bank's 8 track send 1.
- **Send 2** -  Adjust the current bank's 8 track send 2.
- **Send 3** -  Adjust the current bank's 8 track send 3.
- **Send 4** -  Adjust the current bank's 8 track send 4.
- **Scales** - Adjust the current Scale, current Key, whether chromatic or inkey (F8)
  - to change top key (C, G, D, A, E, B) press (F2 - F7) for the bottom keys, press [SHIFT + F2-F7]
  * **NOTE** I need to hook up the knobs for these changes, coming soon.
- **Scale** Layout Change to 4th, 3rd layouts etc (Push like)
- **Clip** - Adjust the currently selected clip's Play start, Play end, Loop start, Loop end, Loop on/off, shuffle and eccent percentage.
- **Cross Fade** Switch from A, Both, B settings.
- **Master** - Adjust Master track's Volume and Pan
- **Groove** - Adjust Global Groove Shuffle rate, Shuffle amount, Accent rate, Accent amount, Global percentage, enable/disable global groove.
- **Frame** - Switch between Bitwig's UI elements Arrange, Mix, Edit, Note edit, Automation, Device, Mixer, Full screen; Toggles - Markers, Sequencer follow, Track height, Clip Launcher, Crossfade, FX, I/O and Large meters
- **Accent** - Set the accent of the pads.

# Parameter Controls

## Parameter Banks

When in Device Mode allows the selection of the **Device**, **Common**, **Envelope**, **Direct**, **Macro**, **Modulation** and **User** parameter banks using the top **F** function buttons (1-7).

When in this selection mode, **F8** will enable/disable the current device.

* Studio [`SELECT`] 
* MK2 [`SELECT`]
* MikroMK2 [`SELECT`]

## Parameter Pages

When in Device Mode changes parameter pages (next/previous) of the current parameter bank. This display updates with the name of the current page as the jog wheel scrolls through each page.

* Studio [`SHIFT + JogWheel`] 
* MK2 [`SHIFT + JogWheel`]
* MikroMK2 [`SHIFT + JogWheel`]

# Tempo Controls

## Tap Tempo

Uses Bitwig's native tap tempo algorithm.

* Studio [`TAP`] 
* MK2 [`SHIFT + NOTE_REPEAT`]
* MikroMK2 [`SHIFT + NOTE_REPEAT`]

## Tempo

Change tempo 1 bpm increments.

* Studio [`TAP press + JOGWHEEL`] 
* MK2 [`TEMPO press + JOGWHEEL`]
* MikroMK2 [`NOTE_REPEAT press + JOGWHEEL`]

Change tempo 100th bpm incrments.

* Studio [`SHIFT + TAP press + JOGWHEEL`] 
* MK2 [`SHIFT + TEMPO press + JOGWHEEL`]
* MikroMK2 [`SHIFT + NOTE_REPEAT press + JOGWHEEL`]

Shows tempo indicator in Maschine display.

* Studio [`TAP longpress`]
* MK2 [`TEMPO longpress`]
* MikroMK2  N/a

## Metronome

Toggles the metronome on/off.

* Studio [`METRO`] 
* MK2 [`SHIFT + PLAY`]
* MikroMK2 [`SHIFT + PLAY`]

Toggles metronome ticks on/off.

* Studio [`SHIFT + METRO`] 
* MK2 [`SELECT + PLAY`]
* MikroMK2 [`SELECT + PLAY`]

Set metronome volume.

* Studio [`METRO press + JOGWHEEL turn`] 
* MK2 [`N/A yet`]
* MikroMK2 [`N/A yet`]

# Transport Control

## Play

Plays the transport.

* Studio [`PLAY`] 
* MK2 [`PLAY`]
* MikroMK2 [`PLAY`]

Stops and rewinds the transpot play head to 0.

!!!! Currently [SELECT + RESTART]

* Studio [`PLAY doubletap`] N/A
* MK2 [`PLAY doubletap`] N/A
* MikroMK2 [`PLAY doubletap`] N/A

## Restart

Rewinds the transport play head to 0 and starts the transport.

* Studio [`RESTART`] 
* MK2 [`RESTART`]
* MikroMK2 [`RESTART`]

Rewinds the transport play head to 0 and stops the transport.

* Studio [`SELECT + RESTART`] 
* MK2 [`SELECT + RESTART`]
* MikroMK2 [`SELECT + RESTART`]

Toggles the enabled state of the arranger loop in Bitwig Studio.

* Studio [`SHIFT + RESTART`] 
* MK2 [`SHIFT + RESTART`]
* MikroMK2 [`SHIFT + RESTART`]

## Record

Starts recording in the Bitwig Studio arranger transport.

* Studio [`RECORD`] 
* MK2 [`RECORD`]
* MikroMK2 [`RECORD`]

Toggles clip launcher overdubbing in Bitwig Studio.

* Studio [`SHIFT + RECORD`] 
* MK2 [`SHIFT + RECORD`]
* MikroMK2 [`SHIFT + RECORD`]
