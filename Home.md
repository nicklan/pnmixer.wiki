PNMixer
=======
PNMixer is system tray sound mixer.  Running with the HighContrast theme it looks like this:
[[in_tray.png|alt=Running in the tray with HighContrast theme]]


PNMixer currently supports ALSA and Pulse audio.  It is written in C, depends only on GTK+, and does not require Gnome.

PNMixer integrates nicely into desktop environments that don't have a panel and therefore can't run a mixer applet. In particular it's been used quite a lot with tint2.

PNMixer is a fork of [OBMixer](http://jpegserv.com/?page_id=282) with a number of additions.  These include:

- Volume adjustment with the scroll wheel
- Textual display of volume level in popup window
- Continuous volume adjustment when dragging the slider (not just when you let go)
- Use system icon theme for icons and use mute/low/medium/high
  volume icons
- Configurable middle click action (default is mute/unmute)
- Preferences for:
	- volume text display
	- volume text position
	- icon theme
	- amount to adjust per scroll
	- middle click action

Latest version is [here](https://github.com/downloads/nicklan/pnmixer/pnmixer-0.2.tar.gz)

There is also an [AUR Package](http://aur.archlinux.org/packages.php?ID=48899) for Arch

Screenshots
===========
***
[[in_tray.png|alt=Running in the tray with HighContrast theme]]  
Running in the tray with HighContrast theme.
***
[[popup.png|alt=Left click popup]]  
Left clicking the icon brings up the master volume control.  A full mixer is launched by clicking 'Volume Control'.
***
[[prefs.png|alt=Preferences window]]  
The preferences window
***