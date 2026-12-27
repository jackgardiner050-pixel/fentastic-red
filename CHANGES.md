# FENtastic Red: changelog and source comparison

## Changelog
**Skin 1.0.25.1** (from FENtastic 1.0.25, commit dd82215)
- Added Red Light as a search provider for movies and TV shows.
- The TRAKT Lists button on the search window opens Red's own lists when Red is selected.
- Separate add-on ID, so official updates cannot overwrite it.

**Helper 0.6.20.1** (from FENtastic Helper 0.6.20a, commit fbb9975)
- Add-on ID and path changes only.

## Functional changes (7 added lines)
| File | Lines | Purpose |
|---|---|---|
| `xml/Variables.xml` | 1 | Shows "Red Light" as the provider name |
| `xml/Variables.xml` | 1 | Adds Red to the provider cycle after Seren, only while Red is enabled |
| `xml/Variables.xml` | 1 | TRAKT Lists button opens Red (it would otherwise fall through to FEN) |
| `xml/Variables.xml` | 2 | Red movie and TV search routes for the results window |
| `xml/Custom_1107_SearchDialog.xml` | 2 | Red movie and TV entries for the simple search dialog |

## Identity changes (ID text only)
| File | Purpose |
|---|---|
| Skin `addon.xml` | New ID, name, version, helper dependency, "unofficial fork" summary |
| Skin `Home.xml`, `SkinSettings.xml`, `Includes_Home.xml`, `Custom_1116_StartHelp.xml`, `Custom_1121_SearchResults.xml` | Call the renamed helper |
| Skin `Custom_1117_ExtraInfoContent.xml` | Changelog entry and version lookup |
| Helper `addon.xml` | New ID, name, version, description |
| Helper `service.py` | Ratings run only for this skin ID |
| Helper `MDbList.py`, `xmls.py`, `version_monitor.py`, `search_utils.py`, `cpath_maker.py`, `custom_actions.py` | Data paths and self-references |
| Both: `CHANGES-FORK.txt` (new) | Attribution and notice of modification |

The second commit in this repository shows every changed line.

## Audit
Providers are numbered in the skin string `current_search_provider`: 0 FEN, 1 FEN Light, 2 Umbrella, 3 POV,
4 Seren, and now 5 Red Light. `Variables.xml` turns the number into a name, the next provider and a plugin URL.
The helper only handles the keyboard and search history and knows nothing about providers.
It had to be repackaged only because it hardcodes the skin's ID.

FENtastic Plus also uses number 5, but writes Red's rows directly into its rebuilt search window and picks providers
from a Python dialog. No Plus code was copied.

Red's ID is `plugin.video.redlight`. The routes were read in four published copies (1.8.5, 2.4.2, 2.6.5, 2.16.1):
- Results window: `mode=build_movie_list&action=tmdb_movies_search&query=` and
  `mode=build_tvshow_list&action=tmdb_tv_search&query=`
- Simple dialog: `mode=navigator.search_history&action=movie|tvshow`
- TRAKT button: `mode=navigator.my_content`

**Unresolved:** those copies are republished on GitHub by third parties. Red's official server turns away downloads from
anything but Kodi, so its current release was not inspected. If Red returns nothing on the device, check its version first.
The official FENtastic repository page returned 404 on 27 December 2026, so this fork is based on the author's GitHub source.

## Validation
**Automated, real desktop Kodi 21.2 (Linux x86, Python 3.13), with stand-in provider add-ons that record each call:**
- All XML parses, and all Python parses as 3.8 syntax.
- The provider cycle includes Red when enabled and skips it when disabled.
- Red search fills the movie and TV rows, and `&` and spaces in a query survive.
- Selecting a movie calls Red's playback route, a show opens Red's seasons, and Back returns to the search window.
- History lists newest first, and re-searching from it uses Red.
- FEN, FEN Light, Umbrella, POV and Seren searches make the same calls as unmodified FENtastic.
- Startup-to-search logs contain the same warnings and errors as unmodified FENtastic (compared with FEN Light selected).
- Red selected, then disabled: empty results, no crash, no other provider called.

**Needs testing on the Fire Stick:**
- Installing from the ZIP files, and the skin-switch prompt.
- Real Red results, artwork, scraping and playback.
- Speed and memory use, remote-control feel, and ratings.

## Known limits
- Only movies and TV are wired up for Red. People, keyword, collection and Trakt-list result rows stay hidden, as for Seren.
- If both FENtastic versions stay installed, both helpers' background services start. The one for the inactive skin only
  wakes every 15 seconds. Disable the unused helper to remove it.
- Restart Kodi after switching between the two skins: they share some in-memory widget values.

Licences are unchanged: GPL-2.0 code, CC BY-SA 4.0 artwork. Original work by Ivar Brandt and Tikipeter.
