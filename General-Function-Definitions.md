# Shift Assignments

Since the **Shift** button on Maschine is low level and not accessible to send/receive external MIDI events, all [`SHIFT`] references below correspond to the following;

* Studio = [`ENTER`]
* MK2 = [`ENTER`]
* MK1 = [`A`]
* MikroMK2 = [`MAIN`]

The Maschine script uses a second modifier referred to as the [`CTRL`] button in the documentation. This control button corresponds to the following;

* Studio = [`D`]
* MK2 = [`D`]
* MK1 = [`D`]
* MikroMK2 = [`CONTROL`]

# Main Section

## CONTROL

* N/A

## STEP

* [`STEP`] Selects StepSequencerView.

## BROWSE

If the controller is a DeviceBankMode (Device, Common, Envelope, Direct, Macro, Modulation, User) activates PresetMode.

* [`BROWSE`] Selects PresetMode for browsing and selecting device presets, pressing [`BROWSE`] again will select the last mode edited.
* [`SHIFT + BROWSE`] Toggles the Bitwig Studio browser panel visibility.

## SAMPLING

* [`SAMPLING`] Toggles between the 3 Bitiwg Studio layouts, **ARRANGE**, **EDIT** and **MIX**.
* [`SAMPLING longpress`] Active's FrameMode to toggle **Edit**, **Automation**, **Device** and **Mixer** panels. 

## ALL

* N/A

## AUTO

Toggles automation write mode.

In Bitwig Studio **ARRANGE** layout;

* [`AUTO`] Toggles the Arranger write automation.
* [`SHIFT + AUTO`] Toggles the Clip Launcher write automation.

In Bitwig Studio **MIX** or **EDIT** layout;

* [`AUTO`] Toggles the Clip Launcher write automation.
* [`SHIFT + AUTO`] Toggles the Arranger write automation.
* [`SELECT + AUTO`] Resets automation overrides.

## F1-F8 Buttons

* Mode specific behavior, see mode definitions.

## ENCODER1-ENCODER8

* Mode specific behavior, see mode definitions.

# Master Section

## VOLUME

* N/A

## NOTE_REPEAT

* [`NOTE_REPEAT`] N/A.
* [`SHIFT + NOTE_REPEAT`] Engages Bitwig Studio's native tap tempo function.

##  SWING

* N/A.

## TEMPO

* [`TEMPO`] N/A.
* [`TEMPO longpress`] Display current tempo on controller.
* [`TEMPO + JOG_WHEEL`] Change BPM in 1 beat increments.
* [`SHIFT + TEMPO + JOG_WHEEL`] Change BPM in 100th beat increments.

## JOG_DIAL

Function dependent on current mode.

### DeviceMode

* [`JOG_WHEEL turn`] Next, previous parameter page

### PresetMode

* [`JOG_WHEEL turn`] Next, previous preset based on the selected category and creator.

## Master < > Arrows

* [`<`] N/A.
* [`>`] N/A.

## ENTER

* [`ENTER`] Controller [`SHIFT`] button.

# Groups A-H Section

* [`D`] Second SHIFT modifier button.
  * See individual functions for application.

In all Views [`SCENE`], [`PATTERN`], [`PAD_MODE keyboard`], [`PAD_MODE drum`] selects next/previous track.

* [`F`] Previous track selection. 
* [`H`] Next track selection. 

In Views [`SCENE`], [`PATTERN`].

* [`C`] Previous Clip bank position. 
* [`G`] Next Clip bank selection. 

# Transport Section

## RESTART

When the transport is stopped, calling this function starts transport playback, otherwise the transport is first stopped and the playback is restarted from the last play-start position.

* [`RESTART`] Restarts the transport.
* [`CTRL + RESTART`] Rewinds the transport play head to 0 and stops the transport.
* [`SHIFT + RESTART`] Toggles the enabled state of the arranger loop in Bitwig Studio.

## Transport < >

Device next/previous navigation.

* [`<`] Previous device of selected track.
* [`>`] Next device of selected track.

## GRID

* N/A.

## PLAY

* [`PLAY`] Toggles the transport play/stop.
* [`SHIFT + PLAY`] Toggles the transport metronome clicks.
* [`SELECT + PLAY`] Toggles the transport metronome ticks.
* [`SELECT + PLAY + JOG_WHEEL`] Adjusts the metronome volume.

## REC

Toggles either the Arranger or Clip Launcher record mode.

In **ARRANGE** layout;

* [`REC`] Toggles the Arranger record mode.
* [`SHIFT + REC`] Toggles the Clip Laucnher overdub mode.

In **MIX** OR **EDIT** layout;

* [`REC`] Toggles the Clip Laucnher overdub mode.
* [`SHIFT + REC`] Toggles the Arranger record mode.

## ERASE

Deletes the selected items in Bitwig Studio if applicable.

The [`ERASE`] button is also used in other contexts, see the Erase page for more information.

* [`ERASE`] Deletes the selected items in Bitwig Studio if applicable. 

# Pads Section

## SCENE

* [`SCENE`] Enters Scene trigger view.
* [`SCENE press after view activation`] Display scene names on the controller.

## PATTERN

* [`PATTERN`] Enters Clip trigger view.
* [`PATTERN press after view activation`] Display clip names on the controller.

## PAD_MODE

* [`PAD_MODE`] Toggles between Play (Keyboard) and Drum (DrumMachine channels) view.

## NAVIGATE

* [`NAVIGATE press`] Enters controller mode selection where selecting the corresponding [`PAD1-16`] selects the active mode.
* [`NAVIGATE release`] Activates the selected mode.

16 Modes by pressing [`Navigate`] and hold, select the Pad to select the mode;
Modes

* [`PAD1`] **Device** - Uses the 8 encoders for parameter values.
* [`PAD2`] **Track** - Adjust the selected Track Volume, Pan, Cross Fader.
* [`PAD3`] **Scales** - Adjust the current Scale, current Key, whether chromatic or inkey (F8)
   to change top key (C, G, D, A, E, B) press (F2 - F7) for the bottom keys, press [SHIFT + F2-F7]
  * **NOTE** I need to hook up the knobs for these changes, coming soon.
* [`PAD4`] **Frame** - Switch between Bitwig's UI elements Arrange, Mix, Edit, Note edit, Automation, Device, Mixer, Full screen; Toggles - Markers, Sequencer follow, Track height, Clip Launcher, Crossfade, FX, I/O and Large meters
* [`PAD5`] **Clip** - Adjust the currently selected clip's Play start, Play end, Loop start, Loop end, Loop on/off, shuffle and accent percentage.
* [`PAD6`] **Accent** - Set the accent of the pads.
* [`PAD7`] **Scale Layout** Change to 4th, 3rd layouts etc (Push like)
* [`PAD8`] **Cross Fade** Switch from A, Both, B settings.
* [`PAD9`] **Send 1** -  Adjust the current bank's 8 track send 1.
* [`PAD10`] **Send 2** -  Adjust the current bank's 8 track send 2.
* [`PAD11`] **Send 3** -  Adjust the current bank's 8 track send 3.
* [`PAD12`] **Send 4** -  Adjust the current bank's 8 track send 4.
* [`PAD13`] **Master** - Adjust Master track's Volume and Pan
* [`PAD14`] **Volume** - Adjust the current bank's 8 track volumes.
* [`PAD15`] **Pan** -  Adjust the current bank's 8 track pans.
* [`PAD16`] **Groove** - Adjust Global Groove Shuffle rate, Shuffle amount, Accent rate, Accent amount, Global percentage, enable/disable global groove.

## DUPLICATE

* [`DUPLICATE`] Duplicates the active selection in Bitwig Studio if applicable.

## SELECT

Context sensitive selection, with track names on controller display.

* [`SELECT`] Displays current track bank tracks 1-8 on [`PAD1-8`], 
  * Press [`PAD1-8`] will select the corrisponding track.
  * Press [`PAD15`] will Page the track bank to the previous 8 tracks.
  * Press [`PAD16`] will Page the track bank to the next 8 tracks.

### In [`PAD_MODE`] DrumView.

* [`SELECT`] Selects the current drum channel.

## SOLO

* [`SOLO press`] 
  * Light Blue pad indicates the selected track.
  * [`PAD1-8`] Toggles the selected track's solo state (Yellow pad active).
  * [`PAD9-16`] Toggles the selected track's monitor state (Blue pad active).

### In [`PAD_MODE`] DrumView.

* [`SOLO press`] Toggles the selected drum channel's solo state.

## MUTE

* [`MUTE press`]
  * Light Blue pad indicates the selected track.
  * [`PAD1-8`] Toggles the selected track's mute state (Green pad active).
  * [`PAD9-16`] Toggles the selected track's record arm state(Red pad active).

### In [`PAD_MODE`] DrumView.

* [`MUTE press`] Toggles the selected drum channel's mute state.

# PAD1-16

Context dependent, see Views description.