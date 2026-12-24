# Yamagi Quake II for the Wii U

Experimental port. It renders with Yamagi Quake II's OpenGL 3.2 renderer
through [gx2gl](https://github.com/vbarros22/gx2gl) (a fork of [ExpansionPak/gx2gl](https://github.com/ExpansionPak/gx2gl)), an OpenGL 3.3 Core
implementation on top of GX2. Needs the Aroma environment.

## Installing

1. Copy `yquake2.wuhb` to `sd:/wiiu/apps/`.
2. Copy the game data to `sd:/wiiu/apps/yquake2/baseq2/`:
   - the full game: the `.pak` files from your copy's `baseq2` folder
     (Steam, GOG or CD), or
   - the free demo: `pak0.pak` from the demo's `baseq2` folder.

The SD card then looks like this:

```
sd:/wiiu/apps/yquake2.wuhb
sd:/wiiu/apps/yquake2/baseq2/pak0.pak
```

### Mission packs

The Reckoning and Ground Zero are built in. Copy each pack's `.pak` files
(and its `music/` folder, if you have one) next to `baseq2`:

```
sd:/wiiu/apps/yquake2/xatrix/pak0.pak   (The Reckoning)
sd:/wiiu/apps/yquake2/rogue/pak0.pak    (Ground Zero)
```

Then pick them in Game → Mods. Other mods run on the base game's code, so
only those that need no game code of their own work.

Configs, savegames and screenshots are written to
`sd:/wiiu/apps/yquake2/baseq2/` (each mission pack has its own folder), and the console log of the last run to
`sd:/wiiu/apps/yquake2/yquake2.log`.

## Controls

The GamePad and Pro Controllers work through SDL's game controller
support. The image is shown on the TV and mirrored to the GamePad.

| Button | Action |
|---|---|
| Left stick / right stick | move / look |
| ZR | fire |
| ZL or A | jump |
| B | crouch |
| R / L | next / previous weapon |
| X | inventory |
| Y | use item |
| D-pad left / right | previous / next item |
| D-pad down | drop item |
| D-pad up or − | help computer |
| Right stick click | center view |
| + | menu |

In the menus, A confirms and B goes back. Change the bindings in
Options → Gamepad, they are saved to `config.cfg`.

## Not supported yet

- Network play (single player only)
- Touch screen and keyboard
- Stencil shadows (`gl_shadows`) and MSAA
- Music: the game plays Ogg Vorbis tracks from `baseq2/music/` when they
  are there; the CD audio of the original release isn't read

Known issues:

- Starting a map can stutter briefly while its textures are uploaded (much shorter since v0.1.2).

## Reporting problems

Every run writes `sd:/wiiu/apps/yquake2/yquake2.log`. Besides the console
output it lists slow frames with a breakdown of where the time went, and
for crashes the faulting address and a backtrace. Attach it to your report,
along with a photo of the screen if something looks wrong.

## Building

See the comment at the top of `wiiu/CMakeLists.txt`.
