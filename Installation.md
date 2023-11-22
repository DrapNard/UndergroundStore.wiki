# Installation guide



## Windows

1. Download the latest version of the launcher from [project releases](https://github.com/DrapNard/InfiniteFusion-Launcher/releases).
2. Run the installer program and follow the instructions.
3. Once installation is complete, open the launcher.


***


## Linux

### Prerequisites

* Install [Winetricks](https://github.com/Winetricks/winetricks)
* Install [Steam](https://store.steampowered.com/about/)
* Install [Protontricks](https://github.com/Matoking/protontricks)
* Download [.Net 6 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.21-windows-x64-installer)

### Installation

1. Download the latest version of the launcher from [the release](https://github.com/DrapNard/InfiniteFusion-Launcher/releases) and uncompressed it to your installation path
2. [Activate Proton](https://github.com/DrapNard/InfiniteFusion-Launcher/wiki/Installation/_edit#activate-proton)
3. [Add the Launcher into steam library](https://github.com/DrapNard/InfiniteFusion-Launcher/wiki/Installation/_edit#add-no-steam-games)
4. Run it for download Proton (Normally after the download you receive a error `You must install .Net Desktop Runtime to run this application` just close the window)
5. After that run Protontricks and select the `Non-Steam shortcut: Pokémon Infinite Fusion Launcher.exe:...` (normally wineprefixe that's run after a time if you have an error `You are using 64-bit WINEPREFIX ...` just click ok)
6. Select `Select the default wineprefix` and click ok
7. Select `Run Explorer` and click ok
8. Go to your download folder and run the installer of .net 6 (`windowsdesktop-runtime-6.0.21-win-x64.exe`) and install it
9. After all close windows of protontricks
10. Now you can launch the launcher with Steam

### Activate Proton

 1. Open Steam and Click on `Steam`
 2. Click to Settings 
 3. In Category `Compatibility` Activate `Enable Steam Play for supported titles` and `Enable Steam Play for all other titles`
 4. Click to `Restart`

### Add No Steam Games

 1. Open Steam and Click `Add a Game`
 2. Click `Add a Non-Steam Game`
 3. Click to `Browse` and select `Pokémon Infinite Fusion Launcher.exe` to your Installation directory and click to `Add Selected Program`
 4. Select the launcher in steam library, right click on it and click to property
 5. In Category `Compatibility` activate `Force the use a specific Steam Play compatibility tool`


***


## MacOS

### Prerequisites:

> *     Install [Brew](https://brew.sh/)
> *     Install [Wine](https://formulae.brew.sh/cask/wine-stable#default)
> *     Install [Winetricks](https://formulae.brew.sh/formula/winetricks#default)
> *     Install [Wineskin Server](https://github.com/Gcenx/WineskinServer#how-to-install) via Brew

### Installation:
1.     Download the latest version of the MacOs [Launcher](https://github.com/DrapNard/InfiniteFusion-Launcher/releases) from the releases page.
2.     Extract the downloaded lancher.
3.     Open Wineskin Winery, the program installed from Wineskin Server.
4.     Click the "+" to the left the "New Engines Available!" text.
5.     Select the "WS11WineX64Bit3.6.0_D3DMetal" engine from the drop-down and confirm the download by clicking the "Download and Install" button.
6.     Click the "Upgrade" button under wrapper version to ensure you have the latest wrapper version.
7.     Select "Create New Blank Wrapper" and enter the name for the application you would like Infinite Fusion to be called.
8.     Wait a bit for the wrapper to create, it is normal for this to take a while.
9.     Once the wrapper has been created, launch the wrapper application, which will be under Applications with the name you gave it.
10.     Click the middle "Winetricks" button and enter ".net" into the search field. Then, open the "dlls" section and check the box for ".netdesktop6"
11.     Press the "Run" button to install this dependency, it's normal for this to take a bit.
12.     Once the installation of .NET finishes, press the "Close" button.
13.     Select the top "Install Software" button and select "Copy Folder Inside."
14.     Grant the Wineskin permissions to where the launcher folder is and select that folder in the file system popup.
15.     A menu will ask what exe to launch normally, select the one that ends in "Infinite Fusion Launcher.exe", not "Updater.exe"
16.     Press the "Ok" button.
17.     Close the Wineskin window if it does not automatically close.
*      The installation is finished!