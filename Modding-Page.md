# Unearthed Modding

## Overview

The Unearthed game supports modding through "mods" that make use of the API provided by the game. A mod is registered by the server owner and (at time of writing) runs on the server side (that is the browser thats serving the game to the others). 

Mods can change tools, blocks and mobs - including adding and changing the game assets. Mods can be single javascript files (where no assets are required) 

The general shape of a mod looks like this in a single file named mod.js:

```
(() => {
    return new class {
        id = "MyUniqueId";
        name = "MyName";
        version = 1;

        // ... life cycle and event methods ...
    }
})();
```

A mod life cycle follows this flow:

1. The mod is invoked and created as above
1. The `onGameStart` is called if it exists
1. The `onWorldStart` is called if it exists
1. The `onTick` is called every frame if it exists
1. The event handlers are called as game state is updated

## Install a Mod


To install a mod:

* Go into "Settings > Server Settings"
* Click Add (to add a Mod)
* Upload a single JS file or a zip file of the mod

## API for Modding

The full API for mods is described here: [https://github.com/kevglass/unearthed/blob/main/src/mods/Mods.ts](https://github.com/kevglass/unearthed/blob/main/src/mods/Mods.ts). While a mod can access other internal state in the game this may not be supported in the future - fair warning.

The key classes

- `ServerMod` - The interface that mods need to implement. Mandatory name, id and version. Everything else is opt-in.
- `GameContext` - The interface that represents the game when you're in the mod code. Use this to interact with the game.
- `MobContext` - The interface that represents any mob (players included) when you're in the mod code. Use this to interact with a specific mob.

## Example Mods in Code 

Theres a few example mods available:

* Hello World Mod - just displays a chat message on world start and replaces an asset 
** [https://github.com/kevglass/unearthed/tree/main/mods/helloworld](https://github.com/kevglass/unearthed/tree/main/mods/helloworld)
* Tool Mod - creates a magic wand that the player can create random blocks with
** https://github.com/kevglass/unearthed/tree/main/mods/toolmod
* World Generate Mod - Generates a flat world with gaps (replaces default world generation)
** https://github.com/kevglass/unearthed/tree/main/mods/worldgenerate
* Switch Mod - create a switch and blocks that can be toggled on and off
** https://github.com/kevglass/unearthed/tree/main/mods/switchblocks
* Bounce Mod - create a new block that the player can bounce on
** https://github.com/kevglass/unearthed/tree/main/mods/bounceblocks

## Debugging

The Javascript console is your friend. The Game API provides the log() and error() functions to allow a mod to print out content in its context to the javascript console. All calls to a mod are wrapped to catch any errors which will also be displayed in the Javascript console in the context of the mod.

In general you want to keep the Javascript console open while you're working on a mod or if anything appears to go wrong.

## Worked Examples

### Changing Assets

### Adding a Tool

### Adding a Block Type

### Reacting to Collisions

### Reacting to Events

How to react to events