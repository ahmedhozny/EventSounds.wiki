# EventSounds Configuration files <img src="https://github.com/killer549/EventSounds/blob/master/icon.png" align="top" width="52">

To set sound for an event: insert sound ID (like this `sound: 10`). 
Get sound ID from [this](https://github.com/killer549/EventSounds/wiki/Sounds) list

To set who can hear the sound `heardby: <value>`

In heardby: 
 - **1** = Player who caused the event to get called. 
 - **2** = Everyone in the server except who caused the event to get called.
 - **3** = All the players.

### For ExternalEventSounds users:
In config.yml , you will find plugin names available and supported by the plugin until now. 

All plugins are disabled by default (`SimpleAuth: false`) . Toggle the value like this (`SimpleAuth: true`) and reload or restart the server. This will let the plugin check for the plugin with true values on enabling.

At the first time, a file with the plugin will be created in the `externalplugins` dictionary. There will be all the events available and same options as in EventSounds (the main plugin). 

_Files might not created if the plugin wasn't found. 

### Information about external plugins and their events: [here](https://github.com/killer549/EventSounds/wiki/Poggit-plugins-(external-plugins))