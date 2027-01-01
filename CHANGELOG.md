# Changes

## 0.13.9

- **Note about a newer version:** at the start of the game one line in the chat tells you when another player has a newer version of Guildon. A switch in the options turns it off.

## 0.13.8

- **Shared Don library:** updated to the current version of the Don addons (number fields in the options, tidier option pages).

## 0.13.7

- **Error on system messages fixed:** some system messages of the game arrive as protected text that addons must not read. Guildon tried to read them for "has gone offline" and raised an error (Comm.lua:115, Map.lua:228). It now skips such messages.

## 0.13.6

- **Alts from your realm only:** the alts line in tooltips names only characters on the player's own realm or in the guild, not every character of the account on other realms.
- **Smoother play:** the guild roster is now read in small slices over several frames instead of in one go, so large guilds no longer cause a short stutter every half minute. A message from an unknown sender in the guild channel triggers a new roster read at most every 10 minutes per name.
- **Options in their own window:** the options button, the gear, `/gn options` and the minimap menu open only the Guildon options window, with its own pages plus General. The game's AddOns list keeps a single button that leads there.
- **Tabs and list headers in the game's look:** tabs and the group headers of lists look like the game's own, with plus and minus on the right.

## 0.13.5

- **Smoother play:** fixed a short stutter every few seconds. With the windows closed the guild roster is no longer read anew after every update the game sends, only when the number of members or of members online changed, and at most every 10 seconds. Online and offline notices can come a few seconds later than before; with a window open nothing changes.

## 0.13.4

- **Smoother play:** fixed short stutters. When the game reports no realm name (it can stay empty for a whole session on WoW Forever), every guild name made the addon count through all saved data; the realm is now remembered. Guildon and Guildon: Crafts also share one guild roster instead of each rebuilding it in the same moment, and incoming addon messages of other addons are skipped earlier.

## 0.13.3

- **Names listed twice:** when the game briefly reports an empty realm name, a guild member could appear twice (once with the realm in the name). The last known realm is used now, and names saved that way are merged on login.

## 0.13.2

- **One option for the window style:** the switch "Windows in the game's look" is now the choice "Window style" with "Don look" and "Blizzard look", named the same in every Don addon. Your setting stays as it was.
- **Shared Don library:** updated to the current version of the Don addons.

## 0.13.1

- **Overview in the game's look:** opening the Overview tab no longer switches the window back to the Don look.
- **Members:** all columns fit in the list, names up to about 18 letters show in full, the zone stands inside the list and no longer runs into the census; class symbols in the rows; the census shows only whole lines.
- **Map:** the buttons "My zone" and "You share" are as wide as their text, the member count never sits on a button, the column heads have no gap.
- **/gn diag:** names the last time the window fell back to the Don look, also after a /reload.

## 0.13.0
- **The game's look, out of the box:** the Guildon window and all its pages (members, overview, census) use the game's own frame, tabs, buttons and lists, with the guild crest in the round portrait. Prefer the old look? Turn off "Windows in the game's look" in the options (tab Window); the change applies at once.
- **Options in the game's settings:** all options are now pages under Options > AddOns > Guildon: Map & Members. The gear, `/gn options` and the minimap menu open them there. What the game's settings cannot do, like the preview of the pins, opens in the Don options window from a button. Needs a game restart once; without the game's templates (Classic Era) or with the option off, everything stays in the Don window as before.
- **"Example guild" as a checkbox:** the example guild in the options now shows whether it is on or off.
- **Sorting the member list:** after a click on a column head, names no longer lie on top of each other with class, level and rank one column off.
- **`/gn diag` opens a window:** the report appears in a window you can copy from; `/gn diag chat` prints it in the chat as before.

## 0.12.2

- **Cleaner text in narrow places:** text that is shrunk to fit keeps one font and size, also after the game window changes its size.

## 0.12.1
- **No more rows of "No player named ... is currently playing":** when a guild member logged out while the addon was still sending them data, the chat showed one yellow line per message, most often with the map open. Nothing is sent any more to a member who went offline.

## 0.12.0
- **Your own arrow stays on top:** on the minimap your arrow is drawn above a guild member's pin that lies on it, so the pins can stay fully visible (option "My arrow above the pins", on by default; needs DonMap 1.3.4).
- **Group members without a guild pin:** members of your party or raid no longer get a second dot next to the game's own; option "Group members as pins" brings them back.
- **Pins only clickable with Alt** (option, off by default): clicks and the mouse go through the guild pins to the map and quest pins below; hold Alt for the tooltip, whisper and arrow.
- **/gn mem:** measures the memory of Guildon, Crafts & Recipes and DonMap in the game.

## 0.11.4
- **Hidden surnames on WoW Forever:** with surnames turned off in the game's options, members are no longer whispered as "Name Surname-Surname", and the chat no longer says at login that such a player is not online.

## 0.11.3
- **World map with OpenMap:** guild members show on OpenMap's stitched map (needs DonMap 1.3.3).
- **Level number:** the level below a member no longer grows when you zoom in.

## 0.11.2
- **World map:** a guild member standing under one of Questdon's quest marks can be hovered and clicked again (needs DonMap 1.3.1).

## 0.11.1
- **Surnames on WoW Forever, done right:** members are shown with first name and surname in the list, the overview and the map tooltip, and whispers go to the whole name ("Ratloff Ashbloom"). Your own characters keep their data (moved once to the new names).
- **Map tooltip:** more colour (class in its colour, rank in gold, the level in quest colours) and the clicks on two whole lines.
- **`/gn names`:** shows how the game gives the names (for bug reports).

## 0.11.0
- **Map tooltip:** a new look with the class symbol, name, class and rank, the level on the right and the zone; one line with the clicks.
- **Arrow to a member:** right-click a member's pin (again: off). The arrow follows the member while he moves. It uses DonMap's arrow, or TomTom, or the map pin of the game (option "Arrow to a member").
- **Logging out:** a member who logs out leaves the map at once.
- **Layer:** layer numbers now count the layers the guild reports; `/gn layer` shows what the layer reading sees.
- **Arrow after arriving:** once you reach the member, the arrow shows "Arrived" for a moment and then goes back to your quest or guide.
- **Surnames on WoW Forever:** your own name is now recognised with a surname. You no longer see yourself on the map, and the chat no longer says that a player "Name Surname-Realm" is not online.

## 0.10.0
- **The Don look:** the window you can drag from 720x420 to 1300x900 with the shared look of the Don addons: Overview with tiles, Members with sortable columns, filters All / Online / With Guildon, class symbols, right-click to invite and a census (classes, levels, online by zone; click a class to filter), Map with zones to fold, the member on the map, arrow and whisper.
- **Options in the Don family window** (`/gn options`); the Options tab is gone. Locking, hiding in combat and Shift-scaling the window are gone.
- **Map defaults:** pin sizes 60 % and 65 %, hiding in PvP is off (changed once).
- **Minimap button:** the guild crest with a golden ring, menu with the logo of each part, a line to the options and "Hide minimap button".
- **Window size:** all Don windows share one scale, 80 % by default, set from 60 to 110 % under General > Window in the options window. Saved window sizes are reset once, places stay.
- **Addon list:** the addon has its own logo in the game's addon list.
- **Update note:** new files, so restart the game after updating (a /reload is not enough).

## 0.9.3
- **Shield pin:** the black rim of the shield is now equally thick all around, also on the slanted sides down to the tip.

## 0.9.2
- **Guild crest on the shield pin:** the crest now sits on a smaller shield in your guild's colour instead of a square, so the class colour stays a closed ring around it and the crest is in the middle.

## 0.9.1
- **Guildon: Crafts & Recipes is now optional.** Map & Members only needs DonMap. Install Crafts & Recipes if you want professions, recipes and wishes, and the professions in the member tooltips; your old Guildon data moves over at its first start.

## 0.9.0
- **New required addons: Guildon: Crafts & Recipes and DonMap.** The CurseForge app installs both for you. If you install by hand, download them too and put the folders `Guildon_Crafts` and `DonMap` next to `Guildon` in `Interface\AddOns`, or Guildon does not load.
- Professions, recipes, the wish list, trade and mail help, prices and Profitable are now an addon of their own: **Guildon: Crafts & Recipes** (folder Guildon_Crafts). This one is now **Guildon: Map & Members**. Crafts & Recipes takes over your professions, wishes and prices from Guildon at its first start, and still talks to guild members on Guildon 0.8.
- Guildon keeps the guild map, the member list with classes and alts, the guild emblem and the arrow to a member. With Crafts & Recipes the member tooltips show the professions again.
- One minimap button for all Guildon parts: a click shows the parts to choose from. The overview has a tile that opens Crafts & Recipes. /gn wishes, /gn export and /gn recipes point to /gnc.
- The map pins are drawn by DonMap, the map layer of the Don addons, and look as before. Right-click a member to set the arrow, also without Questdon.
- **Much less guild traffic:** your position only goes to members who look at a map near you (world map open, or the minimap within 800 yards), and every 60 seconds while you stand still; data of members who left the guild is dropped after 30 days; up to 8 messages go at once, then one per second, and messages that have to wait are sent later instead of being lost.
- Window style from DonCore, the common base of the Don addons.

## 0.8.2
- The tab Profitable is now off by default, so the window stays focused on the guild. Switch it on in Options, section Tabs.

## 0.8.1
- A recipe someone in the guild wants drops for you: a chat line names who wants it (click the name to whisper), and the ones who want it read who found it. Only for your own loot, in addition to the tooltip line.

## 0.8.0
- About 440 more WoW Forever recipes: the new Forever recipes from the game client data and the specialisation recipes (Armorsmith, Weaponsmith, Dragonscale, Elemental, Tribal, Gnomish, Goblin).
- Recipes the game shows that Guildon's data lacks (also ones you have not learned yet, the WoW Forever profession window lists them all) now appear in the recipe book with their reagents, and recipes known without reagents take them from the game. New command /gn recipes shows them as text to send to the authors.
- Camp recipes for WoW Forever complete with skill and reagents, and Herbalism, Skinning and Fishing now have a recipe book (Incense Candle, Greenhouse, Seed Hybridizer, Camp Chair, Field Guide, Trapper's Workbench, Fish Bowl, Fishing Rack, Fishing Hut). Camp data from ForeverDB.net (https://foreverdb.net).
- Recipes you have not learned yet that your profession window shows are shared with the guild, so everyone sees them in the recipe book and in /gn recipes.

## 0.7.0 (first version for testers)

- Removed the test commands /gn libra, /gn crest and /gn prices. /gn demo and /gn diag stay.
- Wishes are marked received on their own when the crafter's goods come in a trade or when you open the crafter's letter with them, so the list stays short in big guilds.
- Choose the look of the map pins (Map tab, with a preview): guild sign, shield only or a plain dot, always in the class colour.
- Fixed: in the wish form a long hint ("Nobody in the guild knows it yet ...") no longer covers the reagents; the form grows instead.
- Fixed: the Map tab counted "0 members" while the zones were closed.
- Fixed: in the options a description over two lines no longer covers the next row.
- Fixed: reagent names that the game sends later ("Item 2835") now show up in the open wish form.
- Example guild: the members of the list no longer walk along with you on the map; the travellers in many zones stay.

Guildon is the guild's all-in-one helper for WoW Forever and WoW Classic Era. Everything works between members who have Guildon; there is no server, the data travels through the guild's addon channel.

- **Professions and recipes of the guild:** every member's professions with skill, all recipes of a profession with a mark who in the guild can craft them (green when someone is online), search, filters, groups by type (armour by slot, food by buff), reagents with what you have, whisper the crafter with the item link.
- **Wish list:** wish a recipe instead of asking around: amount, "I bring the reagents", "I pay for the reagents" or "short of money", tip, note, for everyone or one crafter. Crafters see the wishes they can craft, accept, mark crafted and sent; you mark it received. Wishes for gathered goods reach the guild's gatherers. Officers may delete wishes; the guild master chooses which ranks count as officers.
- **Trade and mail:** a bar below the trade window and the mailbox puts in the reagents or the goods of an order, one stack per click, fills in the letter and cash on delivery. You accept the trade and send the letter yourself.
- **Prices and profitable crafts:** prices from Auctionator, Auctioneer or aux are shared with the guild (the newest scan counts, odd prices are marked); without an AH addon a short scan at the auction house. The tab Profitable lists recipes by profit per craft (off by default, switch it on in the options).
- **Map:** members with Guildon on the world map and the minimap, a dot in class colour with the level. Share your position with the guild, only with your group, or not at all; hidden in dungeons and when flagged for PvP.
- **And more:** guild cooldowns (transmute, Mooncloth, Salt Shaker), "recipe wanted" with tooltip lines on recipe items, shopping lists, a note when a crafter for your wish comes online, alts linked, member tooltips with professions, the guild emblem, a thanks counter, Questdon's arrow to a member, "crafted in the guild by" in item tooltips, an export of your professions for the guild website (`/gn export`).
- **Try it alone:** `/gn demo` shows an example guild (only on your screen).
- **Your language:** English, German, French, Spanish, Brazilian Portuguese, Russian, Korean and Traditional Chinese.
