Mod support for my OMORI web port (OneLoader too so yay)
(You need to fork it to follow these steps)
================================================================

Adding a mod
------------
1. Put a mod folder, or a .zip, in mods/   (mods/my-mod/mod.json  or  mods/my-mod.zip)
2. git add / commit / push. The workflow runs tools/update-mods-index.js,
   which writes mods/mods.json (the list the loader reads).
   Testing locally? Run:  node tools/update-mods-index.js
3. Open the site. Console lines starting with [OneLoader] show what loaded.

Switches
--------
?nomods on the address starts the game without mods.
Disable one mod: in the console run
    $modLoader.config['mod-id'] = false; $modLoader.syncConfig()
Folder names starting with _ are skipped.

Supported from the desktop version
----------------------------------
Plain files, .jsond/.ymld patches, plugin ordering and parameters, asyncExec
scripts, ES module (.mjs) plugins and scripts, image patches (.olid, needs a
browser with DecompressionStream: Chrome 80+, Firefox 113+, Safari 16.4+).
"exec" scripts run on a best effort basis just before the game starts;
a failure is logged to the console, not fatal.

Old file names
--------------
Mod files named .kel/.pluto/.hero/.aubrey/.omori are accepted when they hold
plain text (they are treated as .json/.yaml/.js). If one is actually encrypted
(it needs the Steam key) the loader skips it and tells you which file.

Not supported
-------------
Encrypted mod files, as above. Mod .ogg audio is served in place of the
port's .m4a; Safari may not decode ogg.
