# artwork-overlay-improvements branch

This branch makes a number of substantial changes and improvements to artwork features, particular as they pertain to coded overlays in games. The following discusses those changes in detail.

## Introduction

libretro/mame2003-plus-libretro includes the ability for coded overlays for a number of games that were black and white, and had physical colour overlays placed on the screen to give the appearance of colour. The changes in this branch include:

* The ability to change the opacity of the overlay on a game-by-game basis (or turn it off).
* A new overlay shape (triangle).
* Tag overlays easily to allow code to alter overlays based on dip switches (for example).
* Added ability to scale artwork by more than a resolution factor of 2 (need fast hardware).
* Documentation (code comments) on how to actually use the overlays in code.

These are outlined below.

### Opacity

As overlays were usually cellophane over the screen, the cellophane was sometimes more visible on certain machines. Some players prefer the cellophane look to be more prominent on their games, while others try to hide the overlay as much as possible, so only the white pixels show colour. Further still, some users don't want the colour and want a pure black and white experience.

A new option is available, taking a value "default" to use whatever the default opacity is, or a whole number from 0 (meaning no overlay) to 25. Additional values of 50 and 70 are useful for debugging.

`mame2003-plus_overlay_opacity = "1"`

As an example, 3 versions of space invaders are shown below, with values 0, 1, and 20.

<p align="center">
<img src="images/invaders-opacity-0.png" width="300"><img src="images/invaders-opacity-1.png" width="300"><img src="images/invaders-opacity-20.png" width="300">
</p>

The use of "0" also has the advantage that if a user wants to use their own overlay, they can still use their own, while setting the opacity to 0 for the inbuilt.

### New Overlay Type: Triangle

A new type of overlay has been added for drawing right angled triangles. Artwork macros for triangles have been added to existing rectangle and circle/disk macros:

```C
#define OVERLAY_TRI(x,y,z,w,c) ...
#define OVERLAY_TRI_NOBLEND(x,y,z,w,c) ...
```

Coordinates of the piece are represent (x,y) and (z,w) in the following situations: 

<p align="center">
<img src="images/triangle-overlay-coordinates.png">
</p>

This allows the drawings of the 4 shapes shown above. An example of this use is in GeeBee. An overlay code snippet:

```C
OVERLAY_RECT( 4*8,  4*8, 5*8, 24*8, OVERLAY_ORANGE )
OVERLAY_TRI(  4*8, 25*8, 5*8, 24*8, OVERLAY_GREEN )
OVERLAY_TRI(  5*8, 24*8, 4*8, 25*8, OVERLAY_ORANGE )
OVERLAY_TRI(  5*8,  4*8, 4*8,  3*8, OVERLAY_GREEN )
OVERLAY_TRI(  4*8,  3*8, 5*8,  4*8, OVERLAY_ORANGE )
```

produces the following overlay snippet (note 4 triangles and long rectangle in centre of image):

<p align="center">
<img src="images/geebee-top.png">
</p>

### Tags on Overlays

Overlay pieces can be optionally tagged with new macros that end with `_TAG` and take a tag name as an argument.

```C
#define COCKTAIL_ONLY           "cocktail"
#define UPRIGHT_ONLY            "upright"
...
OVERLAY_RECT_TAG( UPRIGHT_ONLY, 1*8, 3*8, 2*8, 25*8, OVERLAY_PURPLE )
```

By tagging some overlays, code can decide when to apply an overlay. One use of this is to have different overlays for upright and cocktail mode. Code can then do something along the following lines to choose which overlay to use:

```C
VIDEO_START( geebee )
{
        if( video_start_generic() )
                return 1;

        /* Change overlay based on mode */
        artwork_show(UPRIGHT_ONLY, (readinputport(2) & 0x01) == 0);
        artwork_show(COCKTAIL_ONLY, (readinputport(2) & 0x01) != 0);

        return 0;
}
```

Overlays without tags are always applied, so totally backward compatible with existing overlay code.

### Artwork Resolution

An existing configuration option is `mame2003-plus_art_resolution`. This previously took a default value of 1, or the value 2.

This has been expanded to take any integer from 1 to 8. Note that devices such as raspberry pi do not currently have the power to do more than 2 or 3. And example of this resolution factor is below, at 1, 2 and 4.

<p align="center">
<img src="images/canyon-1.png"><img src="images/canyon-2.png"><img src="images/canyon-4.png">
</p>

## Overlays

Many of the overlays have been overhauled or added. In some cases, overlays for cocktail mode have been added for the first time.

### Space Invaders (invaders)

Overlay based on actual arcade video sources:

https://www.youtube.com/watch?v=1uSzmzZP1s8 

The green overlay was originally too high, so has been adjusted. The red was too low, and should have been just down to the row for the UFO, so has been adjusted. 

Also added an overlay for cocktail mode. This is harder to base on a "standard" given there appear to be so many overlays for cocktails. I've gone with this source:

https://i.ebayimg.com/thumbs/images/g/lDMAAOSw2WheBkDx/s-l225.jpg

which ensures the same look no matter which side of the machine the player is on.

<p align="center">
<img src="images/invaders-opacity-1.png">&nbsp;&nbsp;&nbsp;<img src="images/invaders-cocktail.png">
</p>

## Cosmic Monsters (cosmicmo) and Cosmic Monsters II (cosmicm2)

Overlay comes from this page:

https://www.proxibid.com/Art-Antiques-Collectibles/Collectibles/COSMIC-MONSTERS-II-UNIVERSAL-ARCADE-GAME-SOLD-AS-IS-TURNS-ON-BUT-SCREEN-DOESN-T-OPERATE-PROPER/lotInformation/43093078

The overlay is for Cosmic Monsters II, but we assume they had similar overlays, so apply to both.

Unlike most emulators with an overlay for this game the actual machine seems to suggest the overlay is as below (that is, yellow, cyan, purple, green, yellow).

There is no known photos of an overlay for cocktail mode, so I've made a variant to handle this so both players get the same look from either side.

<p align="center">
<img src="images/cosmicmo-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/cosmicmo-cocktail.png">
</p>

## Datsun 280 ZZZAP (280zzzap)

Overlay based on actual arcade video sources:

https://www.youtube.com/watch?v=0RA-42dPnPk

https://www.youtube.com/watch?v=hmyVEJzgvZ0&feature=emb_logo

Colour is much closer to cyan in videos and photos.

<p align="center">
<img src="images/280zzzap-1.png">
</p>

The game usually has an overlay with a car on screen. This is not included.

## Clowns (clowns, clowns1)

Overlay based on actual arcade video sources:

https://www.youtube.com/watch?v=NajsSj3nRQI

https://www.arcade-museum.com/game_detail.php?game_id=7356

<p align="center">
<img src="images/clowns-1.png">
</p>

## Invaders Deluxe / Space Invaders Part II (invaddlx, moonbase)

Overlay based on actual arcade video sources:

https://www.youtube.com/watch?v=xnuIEFpZOCM

This is specifically for invaddlx, but also works for moonbase.

<p align="center">
<img src="images/invaddlx-1.png">&nbsp;&nbsp;&nbsp;<img src="images/invaddlx-2.png">
</p>

## Invaders Revenge (invrvnge, invrvnga)

Cannot find any actual footage of a real arcade machine. Generally it was just a conversion of Space Invaders. Have adjusted the red overlay from what is generally used to ensure your ship doesn't go partly red when near the top of the screen.

<p align="center">
<img src="images/invrvnge-1.png">
</p>

## Space Invaders II (invad2ct)

Real arcade footage exists but actual overlay colours can't easily be determined. Updated overlays to ensure invaders don't get two overlays on same row. Fixed yellow overlay which was misplaced. Added an extra overlay to ensure player 2 also gets the same number of overlays.

<p align="center">
<img src="images/invad2ct-1.png">
</p>

## Space Stranger (sstrangr)

Overlay colours are based on the upright machine overlays shown in sources:

https://www.rotheblog.com/2019/07/classic-arcade-games/space-stranger-arcade-upright-yachiyo-electronics/

https://www.arcade-museum.com/game_detail.php?game_id=18021

The overlay on the shields appears red in the first, and orange in the second; it is quite possible it was a red overlay on top of the larger yellow overlay, making orange, so orange is used in the overlay.

There is also, shown in the second URL, an overlay for the cocktail variant; just blue and yellow. This is used in cocktail mode, though cocktail mode implementation is broken currently.

<p align="center">
<img src="images/sstrangr-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/sstrangr-cocktail.png">
</p>

## Ozma Wars (ozmawars, ozmawar2, solfight, spaceph)

Overlay based on flyer:

https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=5784&image=2

Can't find any flyers or videos of cocktail version, so have used same overlay with different top and bottom to work in upside down mode.

<p align="center">
<img src="images/ozmawars-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/ozmawars-cocktail.png">
</p>

## Phantom II (phantom2)

Cannot find any actual arcade footage to show there is an overlay, but a light blue colour seems to be the standard used in emulators.

<p align="center">
<img src="images/phantom2-1.png">
</p>

## Gun Fight (gunfight)

Overlay based on actual arcade video sources:

https://www.youtube.com/watch?v=u5vSZyDhFLo

Video of actual arcade machine shows yellow screen.

<p align="center">
<img src="images/gunfight-1.png">
</p>

## The Amazing Maze Game (maze)

Overlay based on actual arcade video sources.

https://youtu.be/KITGPAKABlY

Video of actual arcade machine shows green screen.

<p align="center">
<img src="images/maze-1.png">
</p>

## Space Laser (spclaser, laser, spcewarl)

The only actual screen shots I could find were from: 

https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=3236&image=1

The overlay is on a cocktail version and clearly doesn't actually fit correctly with poor overlaps on the scoring area. So this overlay has attempted to mirror the colours and positions of overlays, but fix the scoring area while maintaining the look and feel of the screenshots.

<p align="center">
<img src="images/spclaser-1.png">
</p>


## Galaxy Wars (galxwars, galxwar2, galxwart, starw)

Overlay based on images from flyer:

https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=431&image=1

Overlays are carefully placed to avoid meteors and titles being cut by two overlay colours.

A slight variant is used in cocktail mode (less colourful scores).

<p align="center">
<img src="images/galxwars-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/galxwars-cocktail.png">
</p>


## Yosaku To Donbei (yosakdon, yosakadoa)

No known overlay exists, so I have just created one here. It can always be turned off by a user using opacity (see above).

<p align="center">
<img src="images/yosakdon-1.png">
</p>


## Miscellaneous

* Added new game Indian Battle (indianbt). Has sound but is missing background music (more a blessing than a curse).
* Added new game Cosmic Monster II (cosmicm2).
* Added another rom set for Yosaku To Donbei (yosakdoa).
