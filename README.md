<p align="center">
  <img src=".github/rift-r.png" alt="Rift logo" width="160">
</p>

<h1 align="center">Rift Forge</h1>

<p align="center">The game editor for Rift: build your own MMORPG. Rift does the rest.</p>

<p align="center">
  <a href="https://github.com/playrift/rift-forge/releases/latest">Download</a> //
  <a href="https://playrift.co">Website</a> //
  <a href="https://playrift.co/docs/">Docs</a>
</p>

<p align="center">
  <a href="https://discord.playrift.co"><img src=".github/discord.svg" alt="Join us on Discord" width="224"></a>
</p>

<p align="center">
  <img src=".github/rift-forge-screenshot.png" alt="Rift Forge with a new project: a field of grass in the 3D view" width="900">
</p>

Build your own online RPG world, from the map and its houses to the
characters, items, skills and interface, then publish it as a realm that players join from Rift Client.
Website: [playrift.co](https://playrift.co).

This repository holds the official, signed Rift Forge releases. It contains no source code.

## Download

Get the latest version from [Releases](https://github.com/playrift/rift-forge/releases/latest), or from
[playrift.co/download/forge](https://playrift.co/download/forge/):

| Platform | File |
| --- | --- |
| macOS (Apple silicon) | `Rift-Forge-<version>.dmg` |
| Windows 10 and 11 (64-bit) | `Rift-Forge-<version>-Setup.exe` |
| Linux (x86_64, Preview) | `Rift-Forge-x86_64.AppImage` |

Every release has a `SHA256SUMS` file and its signature, `SHA256SUMS.sig`, made with the Rift release key. Check a download
before you open it:

```sh
shasum -a 256 -c SHA256SUMS
```

Rift Forge is not notarized by Apple or signed for Windows yet. On macOS, open it the first time with right-click, then
Open. On Windows, choose More info, then Run anyway.

Rift Forge updates itself after the first install.

## Just make games

Rift Forge is a game builder for online RPGs. Drag NPCs, objects and items into your world, attach scripts to them,
press Play and watch it all come to life. Rift Forge takes care of the technical side of an online game: the server,
networking, saving, multiplayer, the client, hosting and updates. Start from our library of plugins instead of from
scratch, so you can just make games.

### Build your world by hand

Drag and drop NPCs, objects, items, lights and sounds straight into the 3D view. Paint terrain, water and plants, and
draw houses, walls, roofs, bridges, docks and dungeons with smart building tools. Everything you place is a node you can
move, change and script.

### Bring it to life with scripts

Attach a Riftlang script to any NPC, object or item: what it says, what it does when clicked, how it fights, what it
drops. Write your game's rules, quests and skills the same way.

### See every change live

Hot reload runs through the whole editor. Change a script, an NPC, an item, a sprite or an interface, and it updates in
Play mode straight away, without restarting.

### Make it look like your game

Your own NPCs, items and equipment. Your own overhead icons, hitsplats and health bars. Your own models, animations and
interface, built in ts2. Import from Blender, glTF or FBX, or use the Rift add-on to animate player rigs.

### Press Build, and it's online

One Build turns your project into a realm. Host it on your own machine, and players reach your realm through the Rift
platform, with no ports to open and no servers to set up.

### Plug and play

Rift is built to be plug and play. You don't have to make everything from scratch: start from our library of plugins,
borrow what you need, remix it, and spend your time on what makes your game yours.

A Rift plugin is full stack. One plugin can bring its own game assets, user interfaces and game scripts together, so
switching it on adds a whole feature: music and a music player, cutscenes, skills with their own interface, controller
movement, pathfinding for NPCs, and more. Switch plugins on and off in the Plugins tab, change their settings, open them
up to see how they work, or write and share your own.

## Features at a glance

- **A drag-and-drop world and game builder**
- **Scripts on any NPC, object or item**, in Riftlang
- **Hot reload** across the whole editor, live in Play mode
- **Custom NPCs, items, equipment, overheads, hitsplats and health bars**
- **Interfaces in ts2**
- **Smart building tools** for houses, bridges, docks and dungeons
- **Custom models and animations**, plus a Blender add-on
- **Plug and play:** full-stack plugins (assets, interfaces and scripts in one), ready to use, borrow from or remix
- **One-click Build** and hosting through the Rift platform, no port forwarding
- **macOS, Windows and Linux** (Preview)

## Getting started

1. Download and install Rift Forge for your platform.
2. Sign in with your Rift account.
3. Create a project: you start with one map square of grass.
4. Press **Build**, then join your realm from Rift Client to play it.

Guides and documentation: [playrift.co](https://playrift.co).

## Related

- [Rift Client](https://github.com/playrift/rift-client): play Rift realms on desktop.
- [Rift Runtime](https://github.com/playrift/rift-runtime): run a Rift realm server.
- [Riftlang](https://github.com/playrift/riftlang): the scripting language for Rift games.
- [ts2 SDK](https://github.com/playrift/ts2-sdk): ts2, the language for Rift game interfaces.
- [Plugins](https://github.com/playrift/plugins): plugins for Rift Forge and Rift Client.

## Support

Questions, feedback and bug reports: [join us on Discord](https://discord.playrift.co). More at [playrift.co](https://playrift.co).
