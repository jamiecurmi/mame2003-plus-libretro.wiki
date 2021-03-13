# artwork-overlay-improvements2 branch

This branch makes a number of changes and improvements to coded overlays in games. The following discusses those changes in detail.

## Introduction

libretro/mame2003-plus-libretro includes the ability to add coded overlays for a number of games that were black and white, and had physical colour overlays placed on the screen to give the appearance of colour. The changes in this branch include:

* Added overlay for Super Bug.
* More accurate overlay for Lazer Command.
* More accurate overlay for Meadows Lanes.
* Added overlay for Depth Charge.
* Added overlay for Sea Wolf.
* Improved colours for The Master of KIN.
* Minor fix to reduce compile warnings on artwork.h.

## Details

### Super Bug (superbug)

Overlay comes from these sources:
* https://www.youtube.com/watch?v=qLV6xV3rhbE
* https://www.youtube.com/watch?v=N61Lacr9IGs
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=3856&image=2

The overlay on the car is originally slightly spikey and larger
than the car, but this is really larger due to difficulty
putting physical overlays in the right spot on a monitor.
We do a little better here by making it just fit, so
there is less bleed close to edges when driving.

<p align="center">
<img src="images/superbug-1.png" width="300">
</p>

### Lazer Command (lazercmd)

Overlay based on:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=1752&image=1

The old overlay had colours the reverse of what was shown above
and also had the green overlay far too bright. This is closer to the
colours shown in the flyer. Note the flyer seems to have a slight
variation of the game, where the walls are solid; this does not seem
to be an option.

<p align="center">
<img src="images/lazercmd-1.png" width="300">
</p>

### Meadows Lanes (medlanes)

Overlay based on:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=1753&image=1
* https://www.arcade-museum.com/game_detail.php?game_id=8653

Basically a green screen. There is a dipswitch option to turn off the
colour overlay, though this can also be done using artwork settings.

<p align="center">
<img src="images/medlanes-1.png" width="300">
</p>

### Depth Charge (depthch)

Overlay based on sources:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=1701&image=1

<p align="center">
<img src="images/depthch-1.png" width="300">
</p>

### Sea Wolf (seawolf)

Overlay based on actual arcade video sources:
* https://www.youtube.com/watch?v=sOfa4q3cobM
* https://www.youtube.com/watch?v=XditKdC7G4I&t=238s

<p align="center">
<img src="images/seawolf-1.png" width="300">
</p>

### The Master of KIN (mastkin)

There appear to be no known dumps of The Master of KIN colour-map PROMs. There also appear to be no known photos of the original game or flyers. So, originally a random set of colours were applied. This made the game a green/brown mess that looked terrible. For example:

<p align="center">
<img src="images/mastkin-old-1.png" width="300"><img src="images/mastkin-old-2.png" width="300">
</p>
<p align="center">
<img src="images/mastkin-old-3.png" width="300"><img src="images/mastkin-old-4.png" width="300">
</p>

Not having access to the original photos, I've attempted to map the colours to something that works with the game. It is in no way meant to be accurate (given no one knows how the game looked) but it is clearly closer to an actual game colour scheme. For example:

<p align="center">
<img src="images/mastkin-1.png" width="300"><img src="images/mastkin-2.png" width="300">
</p>
<p align="center">
<img src="images/mastkin-3.png" width="300"><img src="images/mastkin-4.png" width="300">
</p>

Interestingly, I suspect the sky was meant to be red in the original, as it would make the bottom part (a beating heart) make more sense. But the game looks weird with a red sky, so I've gone for a more traditional blue. If we can find out the original colours we could improve on this (I've tried to contact the original author of the game but have not had any luck).

### Note:

Also confirmed there were no overlays on the original machines:
* Fire Truck (firetrk)
* Bonkers (bbonk)
* Blue Shark (blueshrk)
* Bowling Alley (bowler)
* Desert Gun (desertgu)
