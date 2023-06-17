## Installation
1. Download the latest release
2. Place the `.jar` file into your `plugins` folder
3. Restart your server
4. Now you will be ready for some scripting!

## Writing a script
**Creating scripts with Lulbaite requires some Java knowledge.**
Using LuaJ, you can use and manipulate
all normal Spigot and Java classes and objects.

### 1. Create a script file
First, you need to create a script file under the `scripts` folder
inside the Lulbaite plugin data folder.
For example, you could name it `test.lua`.

### 2. Add script file to scripts.toml
Lulbaite will only load script files that are listed in `scripts.toml`.
Thus, we will add our newly created file to it:

```toml
enabled_scripts = [
  "test.lua"
]
```

### 3. Start coding!
Now all the fun starts!
We will write our first Lua script.

Let's write an event handler
that will tell the player the material id of any block they place.

For this, we need to go check the full class path of the `BlockPlaceEvent` on the [Javadocs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/block/BlockPlaceEvent.html).
In this case, it is `org.bukkit.event.block.BlockPlaceEvent`.

Now we can write our script:

```lua
-- test.lua

registerEvent('org.bukkit.event.block.BlockPlaceEvent', function(event)

    local player = event:getPlayer()
    local placedMaterial = event:getBlockPlaced():getType():name()

    player:sendMessage('Placing ' .. tostring(placedMaterial))

end)
```

### 4. Save and reload!
Save your Lua file and use the `/xscript reload` command to reload your changes.
If your script contains syntax errors,
you will be notified, and the Lua error stack will be printed
to your console.

### 5. Try it out!
Ta-da! You have succesfully created your first Lua script!

![](https://lehtodigital.fi/f/kDeFF)
