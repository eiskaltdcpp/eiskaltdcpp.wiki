Lua scripts should be placed to:
* in Linux:
  * /usr/share/eiskaltdcpp/luascripts/
  * ~/.config/eiskaltdc++/luascripts/
* in macOS:
  * /Applications/EiskaltDC++.app/luascripts/
  * ~/.config/eiskaltdc++/luascripts/
* in Windows:
  * C:\Program Files\EiskaltDC++\resources\luascripts\
  * C:\Program Files (x86)\EiskaltDC++\resources\luascripts\
  * D:\Path to portable version of EiskaltDC++\resources\luascripts\

By default lua is disabled. To enable lua send in chat command:
* `/dcpps UseLua 1`

then send in chat:
* `/luafile startup.lua`

script `startup.lua` run three other lua scripts (`uptime.lua`, `ignore.lua`, `adccommands.lua`), so output command `/help` will contain:

`* *** (ignore.lua) /ignore <nick>, /unignore <nick>, /listignore, /ignorepm <on/off> (curr: on), /permament <on/off> (curr: on), /ignorebots <on/off> (curr: on), /purgelist`

`* *** (uptime.lua) /uptime [show]`

(`adccommands.lua` don't applicable for NMDC hubs)

Example, show uptime:
* `/uptime`

Example, in order to launch script `log.lua` send in chat:
* `/luafile log.lua`

after this `/help` will contain:

`* *** (log.lua) /loghelp for full command listing`

To disable lua send in chat command:
* `/dcpps UseLua 0`