# Graphics Module

The Graphics module is the primary engine module, that you will most likely interact with the most. This module handles all graphics for your project. Specifically, this module allows you to load textures, create animation sets using those textures, and apply the animation sets to Actors (sprites), that can be used to control dynamic visuals (moving graphics things) in your project.

An example of which could be a powerplant in a construction or city game, that requires an animation. This module can also be used for rendering static objects, by use of a single texture, and not specifying a number of frames in the animation set, although it is best used for animated or movement based objects. I also plan on adding a dedicated function for terrain loading, that may be able to load maps from files, as well as draw in both a top-down/side view, as well as a isometric view.

For now, the graphics module contains the following functions:

***

## LoadTexture

`bool LoadTexture(std::string Path, std::string TextureName)`

This function loads textures to the graphics module's list of textures. The function requires you give it a path (tell it where the texture is, the name of the texture, and the file type, i.e. "C:/User/Pictures/MyTexture.png"), and a name for the texture. The name for the texture must be unique, as loading a second texture with a name that is already used in texture storage, will result in the second texture not being loaded, and false being returned.

I recommend using this function in an if statement, i.e:
`if (!Graphics.LoadTexture("C:/User/Pictures/MyTexture.png", "MyTexture"))`
This is to catch errors with the texture not loading properly. If the function returns true, the texture has loaded and should work, if false, an error has occurred and the texture has not loaded.

***

## LoadAnimation

`LoadAnimation(std::string AnimationName, Actor* Actor, std::vector<std::string>Textures, int TileSizeX = 32, int TileSizeY = 32, int TileLeft, int TileTop, int NumOfFrames = 0)`
or:
`bool LoadAnimation(std::string AnimationName, Actor* Actor, AnimDataStruct AnimData)`

The LoadAnimation function creates a new animation set, and loads it to the given Actor. An animation set, is a texture, and all other data necessary for an animation. Every Actor must have at least one animation set, even if there is no animation for the actor, i.e. it uses a static, non animated texture.

An animation set can be loaded in 2 ways (as seen above). The first (the long one) is the one I would recommend to use, as despite it's size, is easier to understand for newer programmers, as it specifies all the required information, and creates an `AnimDataStruct` in the function itself, rather than you having to include the file and create your own. Loading an animation always requires you to specify the following:
1. Name of the animation,
2. The Actor that will have this animation,
3. The texture, or textures, in a list,
4. The width of each frame of animation (i.e. if on a sprite sheet),
5. The height of each frame of animation (i.e. if on a sprite sheet),
6. The Left, starting corner of the animation,
7. The Top, starting corner of the animation,
8. The number of frames the animation has.

### Using a sprite-sheet

With each animation having tile sizes, and a top and left starting position, use of sprite sheets is possible. Imagine a grid in the game battleships. Each row is a letter, and column is a number, and mostly the same concept applies for the engine. The Size of the tile in X/Y determines how many tiles are on each sheet. I.e. if each frame of animation is 32x32, and the sheet is 128x128, the engine will assume there are 4 tiles of animation per each row, and 4 per each column. The Left and Right, specify which of these tiles the animation starts on. It is also recommended you specify the orientation of the animations on the sprite sheet (i.e. horizontal / vertical). By default however, the engine will assume it's horizontal.