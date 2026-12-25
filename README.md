# Campfinder 2.3

> Early release, built for my own play on XI Forever Offline. Bug reports welcome.

**Stop guessing where to level.** Campfinder shows you what's around you, where those mobs gather and how close your training page is to paying out. It's built for XI Forever Offline (75 era) on Ashita v4, by TinyRhino.

<img width="492" height="541" alt="image" src="https://github.com/user-attachments/assets/13fefd86-ec9c-4841-9505-7a03455c5c8f" />
<img width="777" height="651" alt="image" src="https://github.com/user-attachments/assets/d5b1de58-516d-4b55-b885-352ae7ebc993" /> <img width="778" height="703" alt="image" src="https://github.com/user-attachments/assets/718867ef-b945-45de-b238-e98d34808156" />

## Install
1. Download `campfinder-2.3.zip` from the Releases section of this page.
2. Put the `campfinder` folder into Ashita's `addons` folder.
3. In game, type `/addon load campfinder`.

Updating? Unload the addon, replace the `campfinder` folder and load it again. See [CHANGELOG.md](CHANGELOG.md) for what changed.

## On-screen widget
- **Zone and map square:** see where you are, such as `Valkurm Dunes (H-8)`, matching the in-game map.
- **Nearby:** live mobs in view, closest first, with level, count, distance and direction. Aggressive ones show in red.
- **Full zone list:** switch to every mob in the zone whenever you want to plan.
- **Page tracker:** your Field Manual or Grounds Tome kills and the EXP reward, updated as you fight.
- **Page target finder:** under each unfinished mob, it points to one in sight, from a recent widescan, or in the nearest spawn area.
- **Dense spots:** up to three places where mobs cluster, matched to your level or your page.
- **Live spot counts:** get close and see what's up, what isn't in view and when a spot is `CLEAR`.
- **Aggro warnings:** a heads-up when high-level aggressive mobs spawn beside a spot.
- **Directions:** compass heading plus `ahead`, `left` or `behind`.
- **NM alert:** a line at the top when a notorious monster is in sight.
- **NMs in this zone:** level, how it appears, and where its spawn area is.
- **Floor aware:** mobs above or below you are labelled.

## Camp window (`/cf`)
- **450+ camp entries** gathered from player guides, including the Phoenix route and Jaymz's list.
- **Notorious monsters:** 298 NMs across 95 zones, searchable by name or zone.
- **Follows your level**, or set your own range.
- **Best-first ranking**, so the stronger options are at the top.
- **Search** by zone or mob.
- **Filters:** favorites, solo spots, and hiding camps that need CoP, Sky or key access.
- **EXP estimates** per kill, adjusted to your launcher multiplier.
- **Party check:** warns you when a higher-level member is lowering your EXP.
- **Best spawn areas:** zones ranked for your level using the server's own spawn data.
- **Training pages:** every page for the zone, with level range, targets and reward, plus one-click tracking.
- **Tips** on EXP caps, party splits and common mistakes.

## My camps
- **Save the spot you're standing on** with your own name.
- **Find your way back** with distance and direction.
- **Track real results:** kills logged, and EXP per hour after ten minutes of camping.

## Make it yours
- Any installed font, with adjustable size
- Text, title and background colors, with opacity
- Collapsible sections and a choice of how many mobs to list
- Left, right or automatic alignment
- Lock it in place, or bring it back to the middle with `/cf center`

## Commands
| Command | Does |
|---|---|
| `/cf` | Open or close the camp window |
| `/cf 20 30` | Show camps for levels 20 to 30 |
| `/cf auto` | Follow your level again |
| `/cf widget` | Show or hide the widget |
| `/cf center` | Recenter the widget |
| `/cf nm` | List the NMs in your zone |
| `/cf save <name>` | Save your current camp |
| `/cf rate 7` | Set your EXP multiplier |
| `/cf pos` | Show your position and map square |
| `/cf help` | List all commands |

## Good to know
- Mob levels and spawns come from the XI Forever Offline server files.
- The addon only reads from the game. It sends no commands to the server and changes none of its files.
- Dense spots are averages of spawn areas. They ignore walls and leave out night, weather and lottery spawns.
- Widescan is optional.
- NMs popped by ??? points, quests or events (the land kings included, on default settings) are not listed. The widget still alerts you if one is in sight.

## Credits
- Mob data: XI Forever Offline server (GPL-3.0)
- Camp listings: Gamer Escape, HorizonXI and Phoenix XI player guides
- Jaymz: leveling camp list (made for CatsEyeXI) and the report of the dungeon floor bug
- Text rendering: gdifonts by ThornyFFXI (MIT)
- Widget style inspired by trainmon by onimitch
- Map square method based on the boussole map addon by Lucimakis
