# Frequently Asked Questions / Known Bugs

## How to Build Courses

*I hope someone makes a video for me =(.*

## How to Use Courses Database

*I'll make a video when I can.*

## Built-in Gamemodes

There are 3 gamemodes in Beatrun:

1. Data Theft - You need to kill other players and collect Data Cubes from them. After collecting any amount you should deposit them at a given Data Bank.
2. Infection - You need to touch other players and infect them, making them infected as you are.
3. Deathmatch (added by Jonny_Bro) - Just a DM gamemode, nothing special.

## Third Person Animations

I have no intentions to add them.

## Maps

Beatrun maps start with `br_`. Any map would work but those with `br_` tag are designed to be used with this gamemode.

## Flashlight Shadows Fix

This command fixes the bug when you can see your own shadow from your flashlight.

> [!NOTE]
> This bug is may be fixable but I'm not sure.

```lua
r_flashlightdepthtexture 0
```

## "I can't roll! I'm sliding instead of rolling! Gettings stuck after a slide!"

I'm not completely sure why this is happening. Could be hooks load order issue, idk, sorce :shrug:

For now, this what *maybe* can help:

- Changing from Singleplayer to Multiplayer and back.
- Installing/uninstalling VManip (it's not mandatory to play actually, as using x64 version of the game!)
- Installing/uninstalling weapon bases (MW Base for example)
- Switching to/from x64 version of the game.
