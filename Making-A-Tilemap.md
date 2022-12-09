In order to make a tile map, a tile set should be created in advance. After this is done, select `File->New Tilemap` to make a new tile map.

![image](https://user-images.githubusercontent.com/22335998/206596290-efb262f1-5807-476a-abcf-a07b2a8194e8.png)

After this, you should get a new tile map. Please adjust the properties as needed (can do this later):

![image](https://user-images.githubusercontent.com/22335998/206597514-af3eaca5-525f-4dfb-b55d-8aeac626eacf.png)

Note that maps can have different tile widths and heights than the tile set, and tiles from the set will automatically be scaled to this new size. You can also change the width and height of the tile map in tiles and hit the resize button. Note that any resize (even no change) is not undo-able and will clear the undo and redo log. Please be sure you want this. Tiles that are on the edge will get cut off, and new tiles created will be empty.

Once properties adjusted, layers should then be managed. Hit the `Add Layer` button to add layers as needed.

![image](https://user-images.githubusercontent.com/22335998/206598441-c82b6467-de7b-49e5-8ef1-179ce48fe041.png)

In each layer, you can adjust the name. This name corresponds to the tile set name to use for the layer. Below is an example. You can select a layer by clicking, a `*` will indicate the current later. Layers can also be moved up and down with their buttons (if more than one layer is present) and deleted with the `-` button. A layer can have only one tile set, but there can be multiple layers with the same tile set. The layer furthest down will display on top of all other layers (since it's drawn last), meaning that the first layer will be below all other layers.

![image](https://user-images.githubusercontent.com/22335998/206598540-2412fd8c-75a1-4892-84a9-f9229679740b.png)

Note that layers can be managed at any time. The `Canvas` tab is used for actual painting:

![image](https://user-images.githubusercontent.com/22335998/206599978-9b59ad5d-846d-415d-a179-83acd6b458ab.png)

First, select a tile in the `Tile Selector`. Make sure the correct tile set is selected (must match the current layer name). By default, place mode is active, but the current action can be changed with the `Actions` menu.

![image](https://user-images.githubusercontent.com/22335998/206600220-aa446d6e-3f24-418d-8bf7-617056193f48.png)

Place: Place the selected tile on the canvas with left click, erase with right click.
Select: Draw a selection region with left click. Hold left click inside the rectangle and move it around to move the selection. Draw outside the selection to form a new selection. Right clicking will fill the selection with a tile.
Fill: Left clicking on a tile will fill the area of matching tiles with the selected tile. Right clicking on a tile will erase the area of matching tiles.
Pipet: Left click will change the tile selection to the tile clicked on (must be on the same layer).

The `Edit` menu allows you to execute various actions to manipulate the canvas:

![image](https://user-images.githubusercontent.com/22335998/206601097-f9341a7e-d5af-4967-bce8-3312162c462c.png)

Undo: Undoes the last action taken.
Redo: Reverses undoing an action.
Note that there is a maximum of 20 undo and redo actions. Exceeding this will have the system "forget" older actions done.
Copy: Copy the current selection.
Paste: Paste the current selection and select it. Note that this will change the action mode to `Select`.

The tile map can also be managed by the `File` menu.

![image](https://user-images.githubusercontent.com/22335998/206601922-73bbf9c0-4a56-41a3-8c39-1d6bbc720af5.png)

Save: Save the tile map to its current path (will call Save As if no current path).
Save As: Save the tile map to a new location. A save prompt will be given.
Close: Close the tile map.
Delete: Delete the tile map.

Note that any saved tile set or tile map can be re-opened with the `File->Open` option if the item is not open already.

![image](https://user-images.githubusercontent.com/22335998/206602536-390931c9-b6e5-48de-860e-1ad05e5fc216.png)
