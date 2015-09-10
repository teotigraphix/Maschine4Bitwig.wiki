**Note:** Currently as of 09-10-2015, Bitwig Studio 1.2 - 7+ beta is required to run these scripts, once 1.2 is released version 1.2+ will work.

**Note** As these scripts are in alpha, it's important every time you install a new version, update the Controller Editor template. This message will be removed once all templates are stable.

1. Extract the ZIP file and make sure that the folder structure is extracted too. You must end up with one folder containing a lot of js files.
2. Move the folder in the following location depending on your OS:
      * Windows	%USERPROFILE%\Documents\Bitwig Studio\ControllerScripts\
      * Mac and Linux	~/Documents/Bitwig Studio/Controller Scripts/
3. Locate the correct template file for your controller in the `controller-editor` folder, load that in your NI Controller Editor for use in Bitwig.
4. Start Bitwig Studio and open the Preferences dialog and select the Controller Tab.
5. Select *Add controller manually* and choose *Native Instruments-> Maschine Studio, Maschine MK2 or Maschine MikroMK2*.
6. Make sure that for MIDI in- and output the 2nd port is selected;
  * Windows; Maschine Studio In
  * Windows; Maschine MK2 In
  * Windows; Maschine Mikro MK2 In
  * Windows; Maschine Studio Out
  * Windows; Maschine MK2 Out
  * Windows; Maschine Mikro MK2 Out