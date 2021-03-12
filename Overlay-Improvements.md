# artwork-overlay-improvements2 branch

This branch makes a number of changes and improvements to coded overlays in games. The following discusses those changes in detail.

## Introduction

libretro/mame2003-plus-libretro includes the ability for coded overlays for a number of games that were black and white, and had physical colour overlays placed on the screen to give the appearance of colour. The changes in this branch include:

* Added Overlay for Super Bug.
* More accurate overlay for Lazer Command.
* More accurate overlay for Meadows Lanes.
* Improved colours for The Master of KIN.
* Added overlay for Depth Charge.
* Added overlay for Sea Wolf.
* Minor fix to reduce compile warnings on artwork.h.

## Details

### Super Bug

Overlay comes from these sources: */
/* https://www.youtube.com/watch?v=qLV6xV3rhbE */
/* https://www.youtube.com/watch?v=N61Lacr9IGs */
/* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=3856&image=2 */
/* The overlay on the car is originally slightly spikey and larger */
/* than the car, but this is really larger due to difficulty */
/* putting physical overlays in the right spot on a monitor. */
/* We do a little better here by making it just fit, so */
/* there is less bleed close to edges when driving.

### Lazer Command

Overlay based on: */
/* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=1752&image=1 */
/* The old overlay had colours the reverse of what was shown above */
/* and also had the green overlay far too bright. This is closer to the */
/* colours shown in the flyer. Note the flyer seems to have a slight */
/* variation of the game, where the walls are solid; this does not seem */
/* to be an option. */

