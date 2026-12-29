<h1 align="center">
<img src="io.github.kyuyrii.meganimus.svg" width="140" height="140">
  <br>
  Meganimus
</h1>

<p align="center">
  A desktop shortcut creator for games
</p>

<h1 align="center">
<a href="https://snapcraft.io/meganimus">
    <img width='180' alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" />
  </a>
<a href="https://flathub.org/apps/io.github.kyuyrii.meganimus">
    <img width='168' alt='Get it on Flathub' src="https://flathub.org/api/badge?locale=en"/>
  </a>
</h1>

<p align="center">
  <img width="842" height="483" src="metainfo/meganimus_lubuntu.png" />
</p>

## What is Meganimus?
It's an app for creating `.desktop` files for native Linux games, games that run via emulators, and games that run via Wine or UMU.

It's not a launcher, but rather the opposite; it allows you to depend less on launchers.

It's built with PySide6, uses only QtWidgets to integrate well with LXQt, and consequently with KDE.


## About paths
Meganimus uses the `$HOME/App/Meganimus` folder by default, with the exception of the Flatpak version.

In Snapd, if the `home` plug is disconnected, `$SNAP_USER_COMMON/App/Meganimus` will be used.

In the code, `meganimus_dir` is used to correct paths, but it can cause problems if the files are pointing to an existing `meganimus_dir` that is not the current `meganimus_dir`.

In Flatpak, Meganimus uses `$HOME/.var/app/io.github.kyuyrii.meganimus/data/Meganimus`, but the `meganimus-settings.toml` file is located in `$HOME/.var/app/io.github.kyuyrii.meganimus/config/Meganimus/config`.

It is possible to change where the `App/Meganimus` folder will be created using the `MEGANIMUS_HOME_DIR` environment variable.

## About document portal
The Document Portal is automatically used in Snapd and Flatpak when there is no direct path access.

Using it in the shortcut manager doesn't cause any problems.

The paths are converted so Meganimus can create the `.desktop` files with the actual game paths instead of the Document Portal paths.


## About drag and drop
Drag and drop is used in three places: the main window, the Multiple create essences window and Extract GOG game window.

In the main window, only one file or folder can be dropped.

The essence creation window will open, and the name is filled in based on the filename.

When a `.exe` or `.msi` file is dropped, the `Wine` executor is pre-selected, and the Wineprefix is set based on the existence of the `drive_c` folder.

If it's not a `.exe` or `.msi` file, the `Linux` executor will be pre-selected.

If the file or folder is inside a folder that contains the name of an executor, it will be added immediately.

For example, `/home/user/Games/Cemu/Bayonetta 2` will create a `Bayonetta 2` essence that will use the `Cemu` executor.

In `Extract GOG game`, drag-and-drop is only supported outside of Snapd and Flatpak.

## About Extract GOG game
You must have `innoextract` in your `$PATH` to be able to extract Windows games.

The game extraction function will create a subfolder named after the game within your chosen destination path.

The DLC extraction function will simply extract everything into your chosen destination path.

If you are using the Snap or Flatpak version, ensure you grant direct access to the locations where your installers are stored, or use the `Add folder` option.

## About translations
Meganimus translations are `.toml` files; they can be viewed and edited with common text editors.

To test translations, add them to `$HOME/App/Meganimus/translation` or `$HOME/.var/app/io.github.kyuyrii.meganimus/data/Meganimus/translation` if you are using the Flatpak version.

## About dependencies and build
Meganimus itself only needs to have PySide6 available on the system. But to extract Windows games from GOG, you need `innoextract`.

On Ubuntu 26.04, the necessary packages are:
```
make python3-pyside6.qtwidgets python3-pyside6.qtcore python3-pyside6.qtgui python3-pyside6.qtnetwork innoextract
```

The default `PREFIX=` is `$HOME/.local`

To install, use the `make` command.

To uninstall, use `make uninstall`.

## About Wine
Games run via Wine may require GStreamer packages that are not installed by default.

If you are not using a Snap or Flatpak version, it is a good precaution to install the packages equivalent to those found in Ubuntu 26.04:
```
gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-extra gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-vaapi gstreamer1.0-gl libgstreamer1.0-0 libgstreamer-gl1.0-0 libgstreamer-plugins-base1.0-0 libgstreamer-plugins-bad1.0-0 libgstreamer-plugins-extra1.0-0 libsdl2-classic libsdl2-2.0-0 libsdl3-0
```

## About other things
The app icon came from <a href="https://www.svgrepo.com" target="_blank">SVG Repo</a>

The arts and icons are sourced from SteamGridDB. An API key must be added to the Meganimus settings.
