One of the main features of this library is the ability to create and display [sprites](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)).

These can be, for example, simple images that are positioned in the scene with 2d coordinates or much more complex objects with various properties that can be defined completely freely up to complete 3d models.

Most sprite libraries have predefined properties for a sprite, e.g: *texture*, *position*, *rotation*, *opacity*, *tint*
... and have defined a static rendering pipeline that uses these properties to represent the sprites.

[picimo](/spearwolf/picimo/tree/master/packages/picimo) goes one step further and leaves it to the developer *which properties a sprite can have* and *how these properties influence the display*.

The rendering of sprites is done in picimo in three steps:
1. Defining the properties of a sprite
2. Creating sprites
3. Display of sprites using freely defined shaders

