SMP Atlas
================
This is a Map Atlas mod that's fully server-side (client doesn't need to install it).
Uses [Polymer](https://polymer.pb4.eu/latest/) by [Patbox](https://github.com/patbox)!


Features
---
* **Map Atlas** item: The Map Atlas works like a Bundle, but it can only hold up to 64 maps of the same scale. Looking at the Atlas shows you the map you're currently in.
  * Atlases are currently not craftable. You find them in chiseled bookshelves in Strongholds and Woodland Mansions, so they're a rare item by default. Feel free to change this using a datapack :)
  * The Atlas shows a big ? when you're not currently in one of its maps.
  * You can add new maps by inserting maps of the same scale, or by inserting empty maps and then right-clicking while the ? map is shown. This will automatically create a new map on the Atlas' scale level.
  * To look at other maps in an Atlas, hold shift and use WASD+right click to flip through your maps.
* **Zooming upgrade**: Cartography Tables have received some extra functionality. 
  * When zooming out, a map will now retain existing data. 
  * You can now zoom in by combining Shears with a map. This will only work when you're inside the map, and will zoom in on the quadrant of the map that you're in. The rest of the data is lost!


Known Issues (I hope I'll get to them at some point!)
---
* Zooming in and out isn't perfect; map coloring will look slightly different from normal exploration data.
* You can't currently insert maps into the Atlas while in Creative Mode.
* The Atlas has visual glitches in the inventory.
* Chiseled Bookshelves in structures sometimes spawn the wrong way around.


Disclaimer
---
I'm a fairly new modder. I needed this for a server I'm working on and made it as a learning opportunity. Therefore the code is quite messy, and there could be bugs or crashes. But I still figured it might be useful to some others. Feel free to use the code as you please, and improvement suggestions are welcome!
Known issues:
