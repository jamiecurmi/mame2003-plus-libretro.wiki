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
<img src="images/triangle-overlay-coordinates.png" width="400">
</p>

This allows the drawings of the 4 shapes shown above. An example of this use is in Gee Bee. An overlay code snippet:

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
* https://www.youtube.com/watch?v=1uSzmzZP1s8 

The green overlay was originally too high, so has been adjusted. The red was too low, and should have been just down to the row for the UFO, so has been adjusted. 

Also added an overlay for cocktail mode. This is harder to base on a "standard" given there appear to be so many overlays for cocktails. I've gone with this source:
* https://i.ebayimg.com/thumbs/images/g/lDMAAOSw2WheBkDx/s-l225.jpg

which ensures the same look no matter which side of the machine the player is on.

<p align="center">
<img src="images/invaders-opacity-1.png">&nbsp;&nbsp;&nbsp;<img src="images/invaders-cocktail.png">
</p>

## Cosmic Monsters (cosmicmo) and Cosmic Monsters II (cosmicm2)

Overlay comes from this page:
* https://www.proxibid.com/Art-Antiques-Collectibles/Collectibles/COSMIC-MONSTERS-II-UNIVERSAL-ARCADE-GAME-SOLD-AS-IS-TURNS-ON-BUT-SCREEN-DOESN-T-OPERATE-PROPER/lotInformation/43093078

The overlay is for Cosmic Monsters II, but we assume they had similar overlays, so apply to both.

Unlike most emulators with an overlay for this game the actual machine seems to suggest the overlay is as below (that is, yellow, cyan, purple, green, yellow).

There is no known photos of an overlay for cocktail mode, so I've made a variant to handle this so both players get the same look from either side.

<p align="center">
<img src="images/cosmicmo-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/cosmicmo-cocktail.png">
</p>

## Datsun 280 ZZZAP (280zzzap)

Overlay based on actual arcade video sources:
* https://www.youtube.com/watch?v=0RA-42dPnPk
* https://www.youtube.com/watch?v=hmyVEJzgvZ0&feature=emb_logo

Colour is much closer to cyan in videos and photos.

<p align="center">
<img src="images/280zzzap-1.png">
</p>

The game usually has an overlay with a car on screen. This is not included.

## Clowns (clowns, clowns1)

Overlay based on actual arcade video sources:
* https://www.youtube.com/watch?v=NajsSj3nRQI
* https://www.arcade-museum.com/game_detail.php?game_id=7356

<p align="center">
<img src="images/clowns-1.png">
</p>

## Space Invaders Deluxe / Space Invaders Part II (invaddlx, moonbase)

Overlay based on actual arcade video sources:
* https://www.youtube.com/watch?v=xnuIEFpZOCM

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
* https://www.rotheblog.com/2019/07/classic-arcade-games/space-stranger-arcade-upright-yachiyo-electronics/
* https://www.arcade-museum.com/game_detail.php?game_id=18021

The overlay on the shields appears red in the first, and orange in the second; it is quite possible it was a red overlay on top of the larger yellow overlay, making orange, so orange is used in the overlay.

There is also, shown in the second URL, an overlay for the cocktail variant; just blue and yellow. This is used in cocktail mode, though cocktail mode implementation is broken currently.

<p align="center">
<img src="images/sstrangr-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/sstrangr-cocktail.png">
</p>

## Ozma Wars (ozmawars, ozmawar2, solfight, spaceph)

Overlay based on flyer:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=5784&image=2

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
* https://www.youtube.com/watch?v=u5vSZyDhFLo

Video of actual arcade machine shows yellow screen.

<p align="center">
<img src="images/gunfight-1.png">
</p>

## The Amazing Maze Game (maze)

Overlay based on actual arcade video sources.
* https://youtu.be/KITGPAKABlY

Video of actual arcade machine shows green screen.

<p align="center">
<img src="images/maze-1.png">
</p>

## Space Laser (spclaser, laser, spcewarl)

The only actual screen shots I could find were from: 
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=3236&image=1

The overlay is on a cocktail version and clearly doesn't actually fit correctly with poor overlaps on the scoring area. So this overlay has attempted to mirror the colours and positions of overlays, but fix the scoring area while maintaining the look and feel of the screenshots.

<p align="center">
<img src="images/spclaser-1.png">
</p>


## Galaxy Wars (galxwars, galxwar2, galxwart, starw)

Overlay based on images from flyer:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=431&image=1

Overlays are carefully placed to avoid meteors and titles being cut by two overlay colours.

A slight variant is used in cocktail mode (less colourful scores).

<p align="center">
<img src="images/galxwars-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/galxwars-cocktail.png">
</p>

## Omega Race (omegrace)

The overlay was removed in 2019-01-02 based on report that this yellow overlay is not accurate to original hardware. This has been reinstated based on evidence of two sources of original hardware showing overlay colour:
* https://www.youtube.com/watch?v=PTb5JVCPc2g
* https://www.youtube.com/watch?v=BgIYtzccPnw

Also shown as yellow in flyer:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=752&image=1

and in flyer:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=752&image=2

<p align="center">
<img src="images/omegrace-1.png">
</p>

## Avalanche (avalnche)

Overlay based on images:
* https://images.launchbox-app.com/e2efac7f-8256-4345-8854-7b540c6b72fa.png
* https://missilecommand.files.wordpress.com/2019/03/47398407361_f2b8776126_z.jpg
* https://www.arcade-museum.com/images/118/11812420501.jpg

The colour scheme usually used here is not based on evidence from photos. The score in photos is always white, and only in one photo does the white look "cyan", most likely just a colour-balance issue.

Realistically, they are meant to be snowballs, so it is unlikely Atari meant to colour the snowballs cyan.

Exact location of the orange is debateable, as it is missing in one shot and misplaced in another; it is assumed it covered through to the bottom of the final top layer.

<p align="center">
<img src="images/avalnche-1.png">
</p>

## Super Breakout (sbrkout)

Overlay colours are based on the flyer shown here:
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=3417&image=2

The original overlay overlaps the edges, which is authentic to the real machine, though a little ugly and likely just because of limited ability to do overlays back in 1978. For the authentic look, uncomment the definition below and recompile.

`#define USE_AUTHENTIC_OVERLAY 1`

<p align="center">
<img src="images/sbrkout-1.png">
</p>

## Star Castle (starcas)

Overlay based on colours shown in videos:
* https://www.youtube.com/watch?v=D6DkKPy3Q_I
* https://www.youtube.com/watch?v=8HHRCA6CS8k

Overlay is quite visible in a lot of machines so is reproduced faithfully here. Can always be adjusted with opacity option (see above).

<p align="center">
<img src="images/starcas-1.png">
</p>

## Tailgunner (tailg)

Overlay based on colours shown in videos:
* https://www.youtube.com/watch?v=kbm5sw2eHQs 
* https://www.youtube.com/watch?v=9mMjxeSmUrs 

<p align="center">
<img src="images/tailg-1.png">
</p>

## Sundance (sundance)

Overlay based on colours shown in video:
* https://www.youtube.com/watch?v=MPGpq6iTetk

<p align="center">
<img src="images/sundance-1.png">
</p>

## Solar Quest (solarq)

Overlay based on colours shown in videos:
* https://www.youtube.com/watch?v=jQdK9k86Ivw
* https://www.youtube.com/watch?v=I2fKvSmph8g

<p align="center">
<img src="images/solarq-1.png">
</p>

## Dead Eye (deadeye)

Often this overlay is shown with blue trousers on the player. This actually ruins game play and is likely a misplacement of blue that was meant to go on the text below the game field. The game field should be all white as with Gypsy Juggler. I can find no sources for colours, so have assumed colours as in Gypsy Juggler which does have a source:
* https://www.youtube.com/watch?v=aDW51awYLnE

<p align="center">
<img src="images/deadeye-1.png">
</p>

## Gypsy Juggler (gypsyjug)

Video from
* https://www.youtube.com/watch?v=aDW51awYLnE

show that, although people often overlay coloured pants on the juggler, the arcade game did not have these. This overlay follows that shown in the video.

<p align="center">
<img src="images/gypsyjug-1.png">
</p>

## Gee Bee (geebee)

Overlay based on videos and images from:
* https://i.pinimg.com/originals/9b/83/96/9b8396594c729f6f943ab052be1699d3.jpg
* https://www.youtube.com/watch?v=dGPQ3-0W5v8
* https://flyers.arcade-museum.com/?page=flyer&db=videodb&id=3098&image=3

The cocktail version has more colour around the edges, but no colour in the centre. The upright version has more colour in the top centre, but is white at the bottom. We handle both overlays, depending on dip switch (restart required).

<p align="center">
<img src="images/geebee-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/geebee-cocktail.png">
</p>

## Circus (circus)

Overlay colours are based on the video shown here:
* https://www.youtube.com/watch?v=bFm3b7e2tV8 

The original overlay overlaps the edges, which is authentic to the real machine, though a little ugly and likely just because of limited ability to do overlays back in 1977. For the authentic look, uncomment the definition below and recompile.

`#define USE_AUTHENTIC_OVERLAY 1`

<p align="center">
<img src="images/circus-1.png">
</p>

## Ripcord (ripcord)

There does not appear to be any known overlays for this game, so one has been created for completion. It can always be turned off by a user using opacity (see above).

<p align="center">
<img src="images/ripcord-1.png">
</p>

## Crash (crash)

I can't find any evidence of there ever being an overlay for this game, but since this seems to be the accepted overlay often used, I have included it. 

<p align="center">
<img src="images/crash-1.png">
</p>

## Navarone (navalone)

I can find no evidence of there ever being an overlay for this game though there is a common look and feel used on many implementations of an overlay, so a similar look and feel has been added here in that spirit.

There is also an overlay for cocktail mode that is less impressive and less complex due to the screen reversal process limiting what an overlay can do on such setups. We handle both overlays, depending on dip switch (restart required). It can always be turned off by a user using opacity (see above).

<p align="center">
<img src="images/navalone-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/navalone-cocktail.png">
</p>

## Kaitei Takara Sagashi (kaitei)

I can find no evidence of there ever being an overlay for this game. I have created one for it as this game deserves a good overlay as it is a gem that few people know about. There is also an overlay for cocktail mode that is less impressive and less complex due to the screen reversal process limiting what an overlay can do on such setups. We handle both overlays, depending on dip switch (restart required). It can always be turned off by a user using opacity (see above).

<p align="center">
<img src="images/kaitei-upright.png">&nbsp;&nbsp;&nbsp;<img src="images/kaitei-cocktail.png">
</p>

## SOS (sos)

I can find no evidence of there ever being an overlay for this game. I have created a simple one for it here. It works in both upright and cocktail mode. It can always be turned off by a user using opacity (see above).

<p align="center">
<img src="images/sos-1.png">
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
