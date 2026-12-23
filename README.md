# Hulk Overhaul Mod

A free, fan-made mod for **LEGO Marvel Super Heroes** (PC, Steam), by PedroHJordao. Climb buildings, pull yourself over
the roof edge and launch across the city with a charged super jump.

## [Download HulkOverhaulMod_v1.0.zip](https://github.com/pedrohgames6-hub/hulk-overhaul-mod/releases/download/v1.0/HulkOverhaulMod_v1.0.zip)

[![Watch the showcase video on YouTube](https://i.ytimg.com/vi/OfyrqfDZUHU/maxresdefault.jpg)](https://www.youtube.com/watch?v=OfyrqfDZUHU)

> [!IMPORTANT]
> **You need your own original copy of LEGO Marvel's Avengers (PC, Steam), installed on the same PC.**
>
> This mod contains no files from any game. The installer reads your copy, converts the animations, effects and sounds
> on your PC and puts the result into LEGO Marvel Super Heroes. Your copy of Avengers is only read, never changed.

## What you need

- LEGO Marvel Super Heroes, PC version (Steam)
- Your own original copy of LEGO Marvel's Avengers, PC version (Steam), installed on the same PC
- Windows 10 or 11

No DLC and no other programs. After the installation you can play without Avengers, but running the installer again (to
repair or update the mod) needs it again.

## Install

1. [Download the .zip](https://github.com/pedrohgames6-hub/hulk-overhaul-mod/releases/latest) and extract all of it to a
   folder, for example on your Desktop. Do not run the installer from inside the .zip.
2. Close LEGO Marvel Super Heroes.
3. Double-click `HulkModInstaller.exe` and press Enter.
   - "Windows protected your PC"? Click **More info**, then **Run anyway**. New programs without a paid signature get
     this warning.
   - If Windows asks for permission, choose **Yes**.
4. Start the game from Steam and play as the Hulk.

The installer finds both games, makes a backup and does the rest in a few seconds. If it cannot find a game, it lets you
choose the folder. Keep the folder you extracted: the same program uninstalls the mod.

Do you use the "WMI fix", a small `dinput8.dll` that stops the game from crashing at startup? Install it before this mod.

## Controls

The mod uses the game's own controls. If you changed them in the options, it follows your choice.

| | Gamepad | Keyboard (player 1) |
| --- | --- | --- |
| **Move** | Left stick | `W` `A` `S` `D` |
| **Jump** | A (PlayStation: Cross) | `J` |
| **Camera** | Right stick | `P` `;` `L` `'` (US layout) |

| Where | What | How |
| --- | --- | --- |
| Ground | Super jump | Hold Jump until the meter is full (1.5 seconds), then release. Stand still to go straight up, or move to go forward. Let go too early and it is cancelled |
| Ground | Grab a wall | Tap Jump next to it |
| Air | Steer | Move |
| Air | Charge the next jump | During a super jump, hold Jump again and release it after landing |
| Air | Grab a wall | Fly into it |
| Wall | Climb | Move up, down, left or right |
| Wall | Climb onto the roof | Keep climbing up at the top |
| Wall | Quick hop up | Tap Jump |
| Wall | Leap up | Hold Jump, then release. The longer you hold, the higher he goes |
| Wall | Leap away | Hold Jump, push Move down, then release |
| Wall | Look around | Camera |
| Wall | Back to the ground | Climb down |

## Settings

Everything can be adjusted or turned off. Open this file with Notepad; every option is explained in it:

```text
<game folder>\mods\lmsh1_pack\hulk\hulk.ini
```

Write decimals with a dot (`1.5`, not `1,5`) and restart the game after changing it. Reinstalling keeps your settings.

## Uninstall

Close the game, run `HulkModInstaller.exe` again, type `2` and press Enter. This removes everything the mod installed and
puts your original files back.

## Problems

- **Your antivirus reports a file.** New mod files that few people have downloaded are often reported by mistake. Compare
  the SHA-256 codes on the [download page](https://github.com/pedrohgames6-hub/hulk-overhaul-mod/releases/latest) with your
  files, and only allow them if the codes match.
- **The game starts, but the Hulk is the same as always.** Check that `dinput8.dll` is next to `LEGOMARVEL.exe`. If it is
  missing, your antivirus probably removed it: allow it and run the installer again.
- **The installer says that a file is missing or that the game is not the Steam version.** In Steam, right-click that game,
  then Properties, Installed Files, Verify integrity of game files. Then run the installer again.

Everything else is explained in [README.txt](README.txt), which also comes in the .zip.

## Report a bug

[Open an issue](https://github.com/pedrohgames6-hub/hulk-overhaul-mod/issues) and attach these two logs. They contain folder
names from your PC, so have a look before you post them.

- `HulkModInstaller.log`, next to `HulkModInstaller.exe`
- `<game folder>\mods\lmsh1_pack\poc_debug.log`

## Support

The mod is 100% free. If you want to support future free mods: [Patreon](https://www.patreon.com/cw/PedroHJordao).

## Legal

This is an unofficial, fan-made, non-commercial project. It is not affiliated with, endorsed by or sponsored by the LEGO
Group, Marvel, Disney, TT Games or Warner Bros. Games. All names, characters and trademarks belong to their respective
owners. You need a legitimate copy of both games. Use the mod at your own risk: it is provided "as is", without warranty of
any kind. Please do not share the converted files. Share this page instead.
