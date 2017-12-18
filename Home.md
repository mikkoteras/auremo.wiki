# Auremo MPD client

Auremo is a graphical standalone client for the Music Player Daemon (MPD). Its purpose is to be a "fancy remote control" for a server that's playing music -- Auremo itself does not play audio. For more information about MPD and the various clients written for it, start by visiting the MPD home page.

## Design

Auremo's design follows a few goals:
* It is and always will be free software.
* It must be self-explanatory enough to be run by a non-technical user without much instruction.
* It must be self-contained and not depend on non-trivial software components or libraries.
* It must be well-behaved: be cleanly uninstallable and keep its data files in a few well-defined (and easily removable) locations.
* It must be developer-friendly: development must not depend on costly software or any third-party libraries. It must be possible to simply open the source code start hacking.
* It should have a good feature set and not lack any obviously necessary features, even when the author has no personal use for them.


Auremo is developed in C# with a WPF/XAML user interface. It can be compiled with Visual Studio which is available free of charge. Most graphics are procedural and image processing software is not necessary for development. While an installer package is provided (and recommended for most end users), Auremo is a single self-contained standalone executable.
