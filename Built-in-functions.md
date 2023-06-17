# Bukkit/Spigot specifics
Lulbaite provides some help functions for accessing the most common Bukkit functionalities.

## Listening for events
We provide a global function `registerEvent(className, handlerFunc)` for registering event handlers.
This uses `PluginManager::registerEvent` with a lambda wrapper under the hood.

**Example: BlockPlaceEvent**
```lua
registerEvent('org.bukkit.event.block.BlockPlaceEvent', function(event)

    local player = event:getPlayer()

    -- org.bukkit.Material is globally available from base.lua
    if (event:getBlockPlaced():getType() == Material.TNT) then
        event:setCancelled(true)
        player:sendMessage('Placing TNT is not allowed!')
    end

end)
```

## Registering commands
Use `registerCommand(label, handlerFunc)` to register commands.
For example, the command below
only works for players,
and it will make the player jump on execution.

Under the hood, this will add a Command instance to the commandMap.
Lulbaite then caches the current callback function locally,
and calls it – this way commands work properly when udpated and reloaded. 

**Example: /jump command**
```lua
registerCommand('jump', function(sender, label, args)

    if (not instanceof(Player, sender)) then
        sender:sendMessage('This command only works for players.')
        return
    end

    local player = sender

    -- Make them jump very high!
    local vel = player:getVelocity():clone()
    vel:setY(1)

end)
```

## Using the scheduler
We provide global `runLater(callbackFunc, delayTicks)` and `runLater(callbackFunc, delayTicks, intervalTicks)` functions.

**Example: runLater**
```lua
-- Run after 5 ticks
runLater(function()
    print('5 ticks passed!')
end, 5)
```

**Example: runTimer**
```lua
-- Run after 20 ticks, repeat every 10 ticks
runTimer(function()
    print('Wooo!')
end, 20, 10)
```

## Adding onDisable hooks
```lua
-- The function will be called when the scripts are disabled/reloaded
__registerOnDisable(function()
    print('Noooooo, they are killing me!')
end)
```

# Base functions from base.lua
Lulbaite evaluates its internal `base.lua` script on every reload.
The file contains some basic bindings and functions:

**Lulbaite: Base bound classes**
```lua
System = luajava.bindClass('java.lang.System')

Bukkit = luajava.bindClass('org.bukkit.Bukkit')
Server = Bukkit:getServer()
PluginManager = Bukkit:getPluginManager()

File = luajava.bindClass('java.io.File')
Material = luajava.bindClass('org.bukkit.Material')
Particle = luajava.bindClass('org.bukkit.Particle')
Sound = luajava.bindClass('org.bukkit.Sound')

plugin = PluginManager:getPlugin('Lulbaite')
logger = plugin:getLogger()
Util = plugin:getUtil()
```
 
## Utility functions

| Function | Description |
| -------- | ----------- |
| `size(T)` | Counts any countable table or list |
| `string.starts(str, startStr)` | Tests if a string `str` starts with the string `startStr` |
| `string.split(str, separator)` | Splits a string into parts using `separator` as the separator |

### ...and more to come!
We use Lulbaite ourselves at [Xeno](https://xeno.fi/).
Thus, we add features when we need them.
Feel free to suggest new features,
or to add pull requests if you come up with something awesome!
