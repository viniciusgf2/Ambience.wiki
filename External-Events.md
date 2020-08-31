# Creating a JEI Plugin
Now that you're done with gradle in [[Getting Started|Getting-Started]], it's time to create your plugin.

To create a custom ambience event for your mod it's very simple all you have to do is set the name of the event from your mod (usually it will be 
an EventHandler class) to the `Ambience.ExternalEvent` event and create an event in the ambience.properties with the name of that event:

# In Ambience.properties file:
Create a new entry for your event bellow the main events:

```event.playerhostile=pvpmusic1,pvpmusic2```

obs.: External events have the highest priorities over all the others events

# In Your Custom EventHandler class:
## To trigger an external event:
It will tell the ambience mod to get the the musics from the configured event.playerhostile to start playing
```
@SubscribeEvent
public static void onTriggerCustomEvent(final CustomEvent.PlayerBecomeHostile event) 
{    
    Ambience.ExternalEvent = new AmbienceEventEvent("playerhostile");               
}
```

## To stop the External Event:
It will make the current external music stop playing and it will continue playing the mod musics
```
@SubscribeEvent
public static void onTriggerCustomEvent2(final CustomEvent.PlayerBecomeFriendly event) 
{    
    Ambience.ExternalEvent.setCanceled(true);      
}
```
