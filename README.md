# Campfinder 2.6

> Early release, built for my own play on XI Forever Offline. Bug reports welcome.

**Stop guessing where to level.** Campfinder shows you what's around you, where those mobs gather and how close your training page is to paying out. It's built for XI Forever Offline (75 era) on Ashita v4, by TinyRhino.

<img width="410" height="508" alt="image" src="https://github.com/user-attachments/assets/cdfc6ffa-adcd-40d0-b1d6-f034ed485bd8" />
<img width="861" height="989" alt="image" src="https://github.com/user-attachments/assets/24d09132-8cb6-4c61-9246-54f3a4a150ca" />
<img width="873" height="986" alt="image" src="https://github.com/user-attachments/assets/281a4c46-d619-43cf-b3f8-bb7d85404036" />

## Install
1. Download `campfinder-2.6.zip` from the Releases section of this page.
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

## Surprise me (`/cf go`)
- **One button, one camp:** a random dense spot for your level, with zone, mobs, EXP and map position.
- **Show me another** until one looks good.
- **Picks carefully:** skips spots with high-level aggro nearby and, unless you allow them, zones that need access.
- **Favors new places:** zones you haven't camped come up more often. A zone counts after 10 kills there or a saved camp.
- **Take me there** keeps the pick on your widget until you arrive.

## Camp window (`/cf`)
- **700+ camp entries** gathered from player guides & other enthusiasts
- **Notorious monsters:** 298 NMs across 95 zones, searchable by name or zone.
- **Follows your level**, or set your own range.
- **Best-first ranking**, so the stronger options are at the top.
- **Search** by zone or mob.
- **Filters:** favorites, solo spots, and hiding camps that need CoP, Sky or key access.
- **EXP estimates** per kill, adjusted to your launcher multiplier.
- **Party check:** warns you when a higher-level member is lowering your EXP.
- **Best spawn areas:** zones ranked for your level using the server's own spawn data.
- **Training pages:** every page for the zone, with level range, every mob that counts and reward, plus one-click tracking.
- **Tips** on EXP caps, party splits and common mistakes.

## My camps
- **Save the spot you're standing on** with your own name.
- **Find your way back** with distance and direction.
- **Track real results:** kills logged, and EXP per hour after ten minutes of camping.

## Make it yours
- Any installed font, with adjustable size
- Text, title and background colors, with opacity
- Set the widget's width and long lines wrap (Settings, or `/cf width 300`)
- Minimize to a small `[+] CF` button (click the zone name, or `/cf mini`)
- Collapsible sections and a choice of how many mobs to list
- Left, right or automatic alignment
- Lock it in place, or bring it back to the middle with `/cf center`

## Commands
| Command | Does |
|---|---|
| `/cf` | Open or close the camp window |
| `/cf 20 30` | Show camps for levels 20 to 30 |
| `/cf go` | Pick a random camp for your level |
| `/cf auto` | Follow your level again |
| `/cf widget` | Show or hide the widget |
| `/cf mini` | Minimize or restore the widget |
| `/cf width 300` | Wrap widget text (0 = off) |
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
- Dragus: camp list, checked against the server data
- Jaymz: leveling camp list (made for CatsEyeXI) and the report of the dungeon floor bug
- Text rendering: gdifonts by ThornyFFXI (MIT)
- Widget style inspired by trainmon by onimitch
- Map square method based on the boussole map addon by Lucimakis
