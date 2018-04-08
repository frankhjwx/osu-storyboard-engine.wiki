# Welcome to the OSU-Storyboard-Engine wiki!

**OSU Storyboard Engine** is a developing Storyboard Creator in python 3.6 by [Yumeno Himiko](https://osu.ppy.sh/u/1806962), [yf_bmp](https://osu.ppy.sh/u/1243669) and [[Mahua]](https://osu.ppy.sh/u/568761).

In this wiki you will learn how this Storyboard Engine is built up and how to use them to create your own Storyboard!

## Structure of the Storyboard Engine
### StoryboardManager
 A class to manage all storyboards inside a beatmap, it also contains backup & restore operations.

### Scene
 Scene is a composition of several objects, we can do operations on Scene like what we do on objects, and it will affect all objects inside one scene. (Note that we do not do conflict checks)

### Object
 Object marks a sprite or an animation of a storyboard, and it contains several commands to manage it's properties.

### Code
 Code is a basic item of a storyboard, it defines a basic command.

### LyricParser
 LyricParser is a class for lyricparsing and character rendering, with character render method & ass reader method, we can generate single character based lyrics quickly.

### BeatmapParser
 Not finished, TBD