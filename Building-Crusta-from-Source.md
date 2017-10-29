### Prerequisites
- To build Crusta from source, you need `Qt5.9` or newer installed preferably with `Qt Creator`. 
- You also need `Pepper Flash player plugin` to view flash dependent content using Crusta. For windows you can install flash [here](https://fpdownload.adobe.com/pub/flashplayer/latest/help/install_flash_player_ppapi.exe).

### Steps
- Clone the github repo via `git clone http://github.com/crustabrowser/crustabrowser`
- Execute `make` and `qmake` in the directory `CrustaBrowser/crusta` (where `crusta.pro` is present) or use `Qt Creator` to load `crusta.pro` and build Crusta (prefer the `release build`).
- Then go to the directory where the build `crusta` is present and copy the directors `3rd party`, `sidepanel` and `speeddial` from the cloned directory to the build directory.

