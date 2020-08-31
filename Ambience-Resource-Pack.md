The Ambience Reource Pack add the sounds that will be listed in the speaker and the alarm blocks to be played, they have to be added to the game as a default minecraft resource pack because it plays as a vanilla block sound in the game.

## To add sounds to the resource pack:
1. Download the base texture pack [here](https://mega.nz/file/6Q0HhAbD#g5B60BRqFogz0B_UXbYCllbE66a_XmlSkaWF3XWXPJw).
2. Extract the .zip somewhere in your disc
3. Locate the ../AmbienceSounds/assets/ambience/sounds.json file inside the folder
4. Add the new entry bellow the last one (don't forget to put a comma after the last entry) for your sound like that:
```
   "windmill": {
        "category": "block",
        "sounds": [
            {
                "name": "ambience:windmill",
                "stream": false
            }
        ]
    }
```
5. Add your .ogg file in the ../AmbienceSounds/assets/ambience/sounds folder.