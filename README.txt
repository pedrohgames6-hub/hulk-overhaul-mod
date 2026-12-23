==============================================================================
  Hulk Overhaul Mod v1.0 for LEGO Marvel Super Heroes
  by PedroHJordao
==============================================================================

IMPORTANT NOTICE - NO GAME ASSETS INCLUDED
------------------------------------------------------------------------------
This package contains original code only: a mod library, a settings file and an
installer. It does NOT contain or redistribute any animation, sound, model,
texture or other file from any game.

Bring Your Own Copy: the installer reads what it needs from YOUR OWN installed
copy of LEGO Marvel's Avengers, converts it on YOUR PC and puts the result into
your LEGO Marvel Super Heroes folder. Nothing is downloaded or uploaded. Your
copy of LEGO Marvel's Avengers is only read, never changed.

Please do not share the converted files. Share this package instead.


FEATURES
------------------------------------------------------------------------------
  * Wall Climbing        Grab almost any building and climb it in every
                         direction, leap by leap.
  * Edge Mantling        Reach the top and the Hulk pulls himself up.
  * Charged Super Jump   Hold Jump, fill the meter, and launch across the city.
                         You can charge the next jump while still in the air.
  * Wall Launch          Charge on a wall, then leap up or far away from it.
  * Right-Stick Camera   Look around freely while hanging on a wall.
  * Custom VFX / SFX     Craters, dust, flying stones, wind streaks, camera
                         shake, and sounds for every jump, landing and grip.

Everything can be adjusted or turned off in a settings file (see SETTINGS).
The mod is active when you play as the Hulk. Other characters do not change.


REQUIREMENTS
------------------------------------------------------------------------------
  * LEGO Marvel Super Heroes, PC version (Steam).
  * Your own original copy of LEGO Marvel's Avengers, PC version (Steam),
    installed on the same PC. The installer makes the animations, effects and
    sounds from it. After that you can play without it, but running the
    installer again (to repair or update the mod) needs it again.
  * Windows 10 or 11.

Nothing else: no DLC, no Visual C++ Redistributable, no Python, no unpacking
tools.

Extracted games (GAME*.DAT unpacked into loose files) work too. The installer
uses the original files only: the few that it needs are checked one by one.


INSTALLATION
------------------------------------------------------------------------------
  1. Extract the whole .zip to any folder, for example your Desktop.
     Do not run the installer from inside the .zip.
  2. Close LEGO Marvel Super Heroes if it is running.
  3. Double-click HulkModInstaller.exe and press Enter.
     "Windows protected your PC"? Click More info, then Run anyway (the reason
     is in TROUBLESHOOTING). If Windows asks for permission, choose Yes.

The installer finds both games by itself, makes a backup, converts and installs
everything. This usually takes a few seconds. If a game is in an unusual place,
it opens a window where you choose the folder.

Then start the game from Steam and play as the Hulk. Keep the folder you
extracted: the same program uninstalls the mod.

Do you use the small "WMI fix" dinput8.dll that stops the game from crashing at
startup? Install it BEFORE this mod. The installer keeps it working. To add it
later, uninstall this mod, copy the fix, and install the mod again.


CONTROLS
------------------------------------------------------------------------------
The mod uses the game's own Jump, Move and Camera controls. If you changed them
in the game's options, the mod follows your choice. The defaults are:

                        Gamepad                    Keyboard (player 1)
  Move                  Left Stick                 W A S D
  Jump                  A  (PlayStation: Cross)    J
  Camera                Right Stick                P  ;  L  '   (US layout)

  ON THE GROUND
  Normal jump           Tap Jump
  Super jump            Hold Jump until the meter is full (1.5 seconds), then
                        release. Let go too early and it is cancelled.
     straight up        ...without moving
     forward            ...while moving in the direction you want
  Grab a wall           Tap Jump next to it

  IN THE AIR
  Steer                 Move
  Charge the next jump  During a super jump, hold Jump again and release it
                        after landing
  Grab a wall           Just fly into it

  ON A WALL
  Climb                 Move up, down, left or right
  Quick hop up          Tap Jump
  Wall launch, upwards  Hold Jump, then release. It does not need a full meter:
                        the longer you hold, the higher he goes.
  Wall launch, away     Hold Jump, push Move down, then release
  Look around           Camera
  Edge mantling         Keep climbing up at the top of the wall
  Back to the ground    Climb down


SETTINGS
------------------------------------------------------------------------------
Open this file with Notepad. Every option is explained in it:

  <game folder>\mods\lmsh1_pack\hulk\hulk.ini

Write decimals with a dot (1.5, not 1,5). Letters where a number belongs count
as 0. Restart the game after changing it. Reinstalling keeps your settings.


UNINSTALLATION
------------------------------------------------------------------------------
  1. Close the game.
  2. Run HulkModInstaller.exe again, type 2 and press Enter
     (Uninstall / Restore vanilla).

This removes every file the mod created and puts back every original file from
the automatic backup. The backup, and the list of everything that was
installed, are kept in your game folder while the mod is installed:

  <game folder>\HulkOverhaulMod_Backup\original_files\
  <game folder>\HulkOverhaulMod_Backup\installed_files.json

The mod never changes the game's own .DAT archives or LEGOMARVEL.exe.


TROUBLESHOOTING
------------------------------------------------------------------------------
  Windows Defender or another antivirus warns about the files
     New, unsigned mod files are often reported by mistake, above all a .dll or
     an installer that few people have downloaded yet. Compare the SHA-256
     codes on the download page with your files, and only allow the files if
     the codes match. To see the code of a file, open it on virustotal.com
     (Details tab), or open PowerShell in its folder and type:
     Get-FileHash HulkModInstaller.exe
     "Windows protected your PC" (SmartScreen): More info > Run anyway.

  "Access denied", or the installer cannot write to the folder
     Windows may protect games inside "Program Files". The installer asks for
     administrator rights when it needs them. If it still fails, right-click
     HulkModInstaller.exe and choose "Run as administrator".

  "LEGOMARVEL.exe is not the Steam version the mod was made for"
     In Steam: right-click the game > Properties > Installed Files > Verify
     integrity of game files. Then run the installer again.

  A file of LEGO Marvel's Avengers is missing
     Verify the integrity of that game in the same way.

  "The extracted file ... is not the original one"
     Your extracted game has a modded version of a file the conversion needs.
     Put the original file back, or verify the game's files in Steam to get
     its GAME*.DAT archives back. A modded sound is only left out.

  The game starts but the Hulk is the same as always
     Check that dinput8.dll is in the game folder, next to LEGOMARVEL.exe. If
     it is missing, your antivirus probably removed it. Restore it and allow
     it, or run the installer again.

  Another mod uses dinput8.dll
     Only one can be active. The installer tells you, backs up the other one
     and gives it back when you uninstall this mod.

  Local co-op
     Written to work with two players, but not play-tested yet. Reports are
     welcome.

  Where are the logs?
     Installer:  HulkModInstaller.log, next to HulkModInstaller.exe
     Game:       <game folder>\mods\lmsh1_pack\poc_debug.log
     Please attach both when you report a bug (see LINKS). They contain folder
     names from your PC, so have a look before you post them.


LINKS
------------------------------------------------------------------------------
  Support Future Free Mods (Patreon): https://www.patreon.com/cw/PedroHJordao
  Showcase Video (YouTube): https://www.youtube.com/watch?v=OfyrqfDZUHU
  Downloads (GitHub): https://github.com/pedrohgames6-hub/hulk-overhaul-mod
  Report a Bug: https://github.com/pedrohgames6-hub/hulk-overhaul-mod/issues


LEGAL DISCLAIMER
------------------------------------------------------------------------------
This is an unofficial, fan-made, non-commercial project. It is 100% free.

It is not affiliated with, endorsed by or sponsored by the LEGO Group, Marvel,
Disney, TT Games or Warner Bros. Games. LEGO, Marvel, the Hulk and all related
names, characters and trademarks belong to their respective owners.

You need a legitimate copy of both games. Use this mod at your own risk: it is
provided "as is", without warranty of any kind.

Credits: file format research by Luigi Auriemma (ttgames.bms) and the
TTGames-Workshop project by Loomirr. No code from either is included. Built
with GCC and MinGW-w64, whose runtime libraries are linked in under the GCC
Runtime Library Exception and the MinGW-w64 runtime license.
