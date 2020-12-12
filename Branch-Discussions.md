# artwork-overlay-improvements branch

This branch makes a number of substantial changes and improvements to artwork features, particular as they pertain to coded overlays in games. The following discusses those changes in detail.

## Introduction

libretro/mame2003-plus-libretro includes the ability for coded overlays for a number of games that were black and white, and had physical colour overlays placed on the screen to give the appearance of colour. The changes in this branch add the ability to:

* Change the opacity of the overlay on a game-by-game basis (or turn it off).
* Add a new overlay shape (triangle).
* Tag overlays easily to allow code to alter overlays based on dip switches.

These are outlined below.

### Opacity

