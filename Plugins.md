# Plugins
GDPyS has native support for plugins. These allow to extend the functionallity of GDPyS without the need to directly edit the GDPyS code.

## How to install existing plugins?
Installing existing plugins is trivial. All you need is get the plugin you want and place it in the `plugins` directory. After that, all you need is to start up GDPyS and it will be loaded. You can tell when the plugin is loaded when you see the message `Loaded <plugin filename>`.

## How to develop your own plugin?
Developing plugins has been made as easy as possible due to the usage of listeners. TODO: FINISH THIS

```py
### Example plugin. Will be replaced when i finish this wiki
from plugins.gdpys.listeners import listener # Imports the listeners

@listener.event #listener function
async def on_send_friend_request(accountid, toaccountid, comment): #this function is called when a friend req is called alongside other data
    print(comment)
```