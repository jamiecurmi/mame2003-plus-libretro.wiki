# artwork-overlay-improvements branch

This branch makes a number of substantial changes and improvements to artwork features, particular as they pertain to coded overlays in games. The following discusses those changes in detail.

## Introduction

libretro/mame2003-plus-libretro includes the ability for coded overlays for a number of games that were black and white, and had physical colour overlays placed on the screen to give the appearance of colour. The changes in this branch include:

* The ability to change the opacity of the overlay on a game-by-game basis (or turn it off).
* A new overlay shape (triangle).
* Tag overlays easily to allow code to alter overlays based on dip switches (for example).
* Added ability to scale artwork by more than a factor of 2 (need fast hardware).
* Documentation (code comments) on how to actually use the overlays in code.

These are outlined below.

### Opacity

# Miscellaneous

* Added new game Indian Battle (indianbt). Has sound but is missing background music (more a blessing than a curse).
* Added new game Cosmic Monster II (cosmicm2).
* Added another rom set for Yosaku To Donbei (yosakdoa).
