## How can I use the plugin without a permission plugin?
You can use the [permissions.yml](https://bukkit.gamepedia.com/Permissions.yml) file with a config like this:
```
server.basics:
  default: true
  children:
    backpack: true
    backpack.size.6: true
```