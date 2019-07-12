[pcgfPluginLib]: https://github.com/GeorgH93/PCGF_PluginLib
[spigot]: https://www.spigotmc.org/resources/19286/
[bukkit]: http://dev.bukkit.org/bukkit-plugins/minepacks/
[githubReleases]: https://github.com/GeorgH93/Minepacks/releases

Minepacks v2 is available in 3 different builds. And can be run in 2 different modes.

## Modes
### Standalone mode
In this mode the plugin will function without any external dependencies.
Some API features will not be available in this mode. Currently: registering custom sub-commands for /backpack

### Normal mode
The normal mode of the plugin requires that the PCGF Plugin lib is installed on the server to work.
This mode is designed for servers that use multiple plugins that depend on the [PCGF PluginLib][pcgfPluginLib].
For a list of added features pleas check this [Advantages of using the PCGF PluginLib](#Advantages-of-using-the-PCGF-PluginLib)

## Builds
### Release
This build automatically switches between normal mode and standalone mode based on the installed dependencies.
It is the most user friendly build and also the build released on [dev.bukkit.org][bukkit] and [spigotmc.org][spigot].

### Normal
This build is the smallest build and uses the normal mode of the plugin.
It requires that the [PCGF PluginLib][pcgfPluginLib] is installed on your server to work.

### Standalone
This build only contains the plugin in Standalone mode.
This builds can be downloaded from the [GitHub releases][githubReleases] page.

## Advantages of using the PCGF PluginLib

* Option to share the MySQL database pool through multiple plugins (configure the database credentials only once)
* Shared commonly used translations between multiple plugins (e.g. for item names)
* Reduced RAM usage (if you are using at least 2 plugins based on that lib)
* Improved performance for the UUID converter