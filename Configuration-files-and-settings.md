# EventSounds Configuration files <img src="https://github.com/killer549/EventSounds/blob/master/icon.png" align="top" width="52">

Configuration files are used to tell the plugin how to act with values put there.
A default file `config.yml` will be created (if it hasn't already) instantly when the plugin get enabled. Everything starts from this file. There you will find events that should be called by core and a list of **plugins that are supported until now**.
All plugins are disabled by default `SimpleAuth: False`, You should enable them by changing the value to true `EconomyAPI: true`. This enables EventSounds to check for plugins with true value **only**.
Afterwards, a file will be created for plugin with true in a dictionary `externalplugins`. Open the file with the plugin name you want and make your own edits!

To set sound for an event: insert sound ID (like this `sound: 10`)

To set who can hear the sound `heardby: <value>`

In heardby: 
 - **1** = Player who caused the event to get called. 
 - **2** = Everyone in the server except who caused the event to get called.
 - **3** = All the players.

### Information about external plugins: [here](https://github.com/killer549/EventSounds/wiki/Poggit-plugins-(external-plugins))