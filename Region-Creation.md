You can create custom regions in your world to play musics when the player are inside of the region, so you can create different regions in your world for different purposes like a region for when you are inside a house or shopping mall, or in a port area, it is up to you how you will define the regions.

## How to add new Regions in the ambience.properties file
1. Locate and open the your ambience.properties file under ambience_music folder.
2. Add a new line like area.[areaname]=[music names separated by comma]

Obs.: The music names must be exactly as the mp3 file name without the extension ".mp3"

## How to create a Region in Game
1. First select your [Soundnizer Tool](https://github.com/viniciusgf2/Ambience/wiki/Soundnizer) in your hotbar.
2. Left-Click with the soundnizer in your hand in any block of the world, it will show the first selected coordinates on the screen if success
3. Right-Click in another block in the world with the soundnizer, it will show the second selected coordinates on the screen if success and show the selected area
4. Enter inside the selected area if you are outside and right-click with the soundnizer tool in the air to open the GUI below for the region create.

![Create Region Screen](https://github.com/viniciusgf2/Ambience/blob/master/curseImgs/create_region.png?raw=true)

* Music List - The musics listed here are the musics configured in the ambience.properties with the tag "area.[region name]"
* Instant Play - The music will play instantaneously when you enter the region, if not seletec it will be put in the play queue and play after few seconds.
* Play at Night? - It will force the music inside the region to overide the night music.

Obs.: To clear an selected area just Shift-Right-Click in the air with the [Soundnizer Tool](https://github.com/viniciusgf2/Ambience/wiki/Soundnizer) in your hand.

## Sub-Regions
If you are inside a region and create another region it will be created as sub-region, the sub-regions have hightest priorities in the playing queue over the parent region. You can create as many sub-regions as you like.