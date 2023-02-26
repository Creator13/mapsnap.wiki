You just edited the map, made a snapshot, but it's exactly the same as the last one! What's going on?

- ### **It takes a while for the map to update**

The slippy map doesn't update instantly. When you upload a new changeset, it needs to be rendered into an image first. This is a continuous process, but it's not instant. It usually takes a minute for your changes to be visible. If the rendering server is overloaded for any reason, it can take a while. You can find more information here, including links to the server capacity: https://wiki.openstreetmap.org/wiki/Servers/Tile_Rendering.

- ### **You have cached tiles**

Mapsnap will sometimes download cached tiles. This means that your computer has stored tiles from earlier, and assumes that these cached tiles are still accurate, even though you've just made a change to the map. This shouldn't happen (see issue: https://github.com/Creator13/mapsnap/issues/3). The easiest way to fix it, is to go to the area you've edited on www.openstreetmap.com in your browser, where you then press Ctrl+F5 to refresh the cache.

- ### **You edited coastline** 

Coastline is rendered far less often than other ways. It may take several days before you see changes made to coastline. More info: https://wiki.openstreetmap.org/w/index.php?title=Coastline&oldid=2461993