# FENtastic Red: Fire Stick install and rollback

The fork installs **alongside** original FENtastic (or FENtastic Plus). It never overwrites them.

## Install
1. Copy both ZIPs to the Fire Stick, for example into `Download` with the Downloader app or a USB/network share.
2. Kodi > Settings > System > Add-ons: turn on **Unknown sources**.
3. Settings > Add-ons > **Install from zip file**, in this order:
   1. `script.fentastic.red.helper-0.6.20.1.zip`
   2. `skin.fentastic.red-1.0.25.1.zip`

   The helper also needs `script.module.requests`. Kodi fetches it from its official repository, so be online.
4. Accept the prompt to switch skin, or go to Settings > Interface > Skin > **FENtastic Red**.
5. Fully close and reopen Kodi once.
6. Skin settings > Search > **Set Search Provider**: click until it reads **Red Light**. The order is
   FEN > FEN Light > POV > Umbrella > Seren > Red Light. The choice is saved.

Red Light must be installed and enabled first, otherwise it is not offered. Red also needs its own TMDb API key set.

## Keep your existing widgets and menus (optional)
The fork starts with fresh settings. To carry over a setup from **original FENtastic** (not Plus: its provider
numbers and settings differ), do this with Estuary as the active skin:
1. Settings > File manager > Profile directory > `addon_data`.
2. Copy `settings.xml` from `skin.fentastic` into `skin.fentastic.red`.
3. Copy `cpath_cache.db` (menus/widgets) and `spath_cache.db` (search history) from `script.fentastic.helper`
   into `script.fentastic.red.helper`.
4. Restart Kodi, switch to FENtastic Red, then run Skin settings > Main menu items > **Remake menus and widgets**.

This copy step has not been tested.

## Roll back
1. Settings > Interface > Skin > choose your previous skin. Its settings are untouched.
2. Settings > Add-ons > My add-ons: uninstall **FENtastic Red**, then **FENtastic Red Helper**.
3. Restart Kodi.

If you enabled one-click trailers in the fork, turn that off before step 1, because it edits Kodi's keymap file.
If the skin will not load, Kodi offers to fall back to Estuary.
