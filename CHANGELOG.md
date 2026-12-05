# Changelog: Traditional Preservation (Vinegar)

## 0.2.54
- Malting Floor Info's list (TP Core's piece list, Core 0.1.94): hovering a heap shows the inventory's own tooltip of
  what it would come off as (Green Malt, the grain as it was, or spent), as in the loot window (user, session 89); a
  right click on a heap gives **Take Off** for that heap only. Needs Core 0.1.94.

## 0.2.53
- **Right-click the tanks in the Info windows to choose the container** (user, 2026-11-22): Vessel Info's tank offers
  Draw Off Wort and Draw Off (fermented wort), and Cask Info's tank Bottle Vinegar by kind of bottle, the same rows as
  the right-click menus (`addDrawOffWort`, `addDrawOffFermented`, shared by both). The buttons are as before.

## 0.2.52
- **In TP Core's station report** (written on each save, for the long-save log): the Fermentation Vessel, Orléans Cask and Malting Floor windows take part
  (`StationReport.add`). Needs TP Core 0.1.56.

## 0.2.51
- **A top-up after foaming lags as it should**: when the day's pours outweigh what is in the vessel now (a tiny batch
  topped up near the brim, then foamed down below the pours), the lag had come out negative, so none. It takes the
  longest lag (`V.LAG_MAX_HOURS`). Regression test in `test_vinegar.lua`.

## 0.2.50
- **Frost** (ROADMAP NEXT 1; user, session 76), on TP Core's Frost ledger by place, sandbox **Frost harms** (on).
  Steeped Grain freezes at 0 C and, frozen through (6 h in all), its sprout is dead: a heap on the Malting Floor
  becomes Spent Grain (state *dead*, band *Frozen*, Take Done takes it off, as old as it has been dead), a carried or
  stored one is swapped for Spent Grain. A Mother of Vinegar in a jar freezes at -3 C, each frozen hour 1/48 of the
  way to rotten. A cask's mother freezes at -3 C and loses a layer for every 6 h frozen, never the last; hours short
  of a layer carry over. Worts, mashes, the vessel and the cask's vinegar keep only pausing; Green Malt and Malt are
  safe. A basement, a fire, a powered fridge never freeze; cooked or burnt items are left to vanilla. Item modData
  `tpvFrost`, cask `tpvMotherFrost`, a heap's `frost` and `deadAt`.
- Console: `TPV.frost(hours)` (default 6) freezes the mothers in jars and Steeped Grain near you, the nearest cask's
  mother and the nearest floor's sprouting heaps; `TPV.cask()` and `TPV.floor()` show the frozen hours.
- Needs TP Core 0.1.52.

## 0.2.49
- **The finished cask's bottles stand on the floor** (ROADMAP NEXT 1; user picked B in `art/cask_bottles_mock.png`):
  the three bottles of the finished overlay floated off the floor beside the cask (two past the floor's edge, one on
  the cask's own footprint). They now stand in front of it, against its right-front foot. The mod icon follows.

## 0.2.48
- **Starters on the slot path** (`art/starter_path_mock.png`): the Fermentation Vessel's yeast has a slot left of its
  tank with an arrow in (Add Starter greyed, Repitch in amber while a batch is underpitched or lagging, used once
  pitched); a full packet dragged onto it pitches, a click or right-click opens Pitch Yeast. The Pitch Yeast button
  is gone. The Orléans cask's mother has a slot each side of the tank: in, Add Mother until one goes in, then the
  mother with its layers; out, the next layer greyed (+1, next in n L), then a green Split that splits a layer into
  an empty jar on a click. A Mother of Vinegar dragged onto the empty slot goes in; a click or right-click on either
  slot opens the mother's menu. The mother button is gone.

## 0.2.47
- **Malting Floor Info built to the approved mock** (`art/all_info_mock.png`): a band (Empty, Malting with sprouting
  and done counts, Waiting when none sprouts, Done, Stale, Rotten; worst first), the Station block (outline icon,
  Place, Working Rate), the four heaps as cells in the malt pattern (`TPCell_Malt`) with the shiels lore beside them,
  Steeped Grain dragged onto them spreads (the drop square is gone), the heaps' list, Take Done (Green Malt icon) and
  Take All buttons, and the notes.

## 0.2.46
- **Orléans Vinegar Cask Info built to the approved mock** (`art/cask_one_tank_mock.png`): a band (Empty, Paused,
  Ready with bottles, Crowded above the air line, Souring with its speed), the Station block (outline icon, Place,
  Season, Working Rate, Mother: layers and the next, Hose: "Vessel Connected"), the pool as one tank (Souring, vinegar
  rising from the foot by strength; Vinegar at full strength) with the mother's layers on top and the 22.5 L air
  line, Bottle Vinegar (n) as a button with the bottle menu, fermented wort dragged onto the tank pours in (the hint
  warns when it would thin the starter below 25%), and one mother button by its size (`art/cask_mother_button_mock.png`:
  Add Mother, Take Mother at one layer, Split Mother from two; the right-click keeps Take at any size). The bars,
  Time Left and Bottles rows are gone. The Mother row reads "1 layer" in the singular.
- **The Fermentation Vessel is one 20 L pool** (user, session 67, as the cask and the incubator): wort, a batch or
  fermented wort, one at a time; any amount pitches (no more whole buckets); wort on fermented wort is refused, draw
  it off first. **Headspace**: full speed at any level, but above the 16 L line a batch in its first half foams over,
  losing up to half of what is above the line by the working rate (20 L at 20 C: about 2 L). **Top-ups on a young
  batch**: more wort than is in, under 20% done, underpitches it (half speed); under 50%, a lag of a day a share added
  (at most 2 days), the day's top-ups counted together; Pitch Yeast with a fresh packet sets it going again. `TPV.batch(litres, pct, "underpitched" |
  "lag")`; the simulation's 20 L runs now lose their foam (golden updated).
- **Fermentation Vessel Info built to the approved mock** (TP Core 0.1.43; then `art/vessel_one_pool_mock.png` for
  the one pool: a single tank named Wort, Fermenting or Fermented, the 16 L line, foam running over and the wort lost,
  Foaming over / Underpitched / Lagging bands, Draw Off as a button; what follows describes the two-tank step before): a band with its state (Soured first, then
  Empty, Paused when too cold, Fermenting with the wort waiting, Ready, Waiting for yeast or for a batch's worth), the
  Station block (outline icon, Place, Season, Working Rate, Hose reading "Cask Connected"), the Wort and Fermented
  tanks in their fluids' colours with the yeast's arrow and alegar's lore, the batch as a Working bar (the time left
  as "about 2 days"), Pitch Yeast with the yeast's icon. While a batch works the Fermented tank holds it as Fermenting
  (`art/vessel_two_tanks_mock.png` E): turning from wort to fermented from the foot, bubbling by the working rate
  under a foam cap, "74%, 3d" under it; no Working block. The Wort tank reads "Souring (2d)". Drag containers of
  wort onto the Wort tank to pour them in, or onto the batch while one works to top it up (step c). The bars are gone; the long "if the
  temperature holds" time string with them.

## 0.2.45
- Temperatures in the game's text read with the degree sign ("12°C", was "12 C"), as TP Core 0.1.37's.

## 0.2.44
- Malting Floor Info's drop square shows Steeped Grain.

## 0.2.43
- The window rows read the station's full name and Info (Fermentation Vessel Info, Orléans Vinegar Cask Info, Malting Floor Info), as vanilla's Fireplace Info and
  Generator Info; the window's title is the bare name. The short "Vessel Info", "Tub Info" and the like are gone.

## 0.2.42
- **The Fermentation Vessel off CraftLogic** (ROADMAP section 12): no crafting window, no Ferment Wort recipe and no
  Finished Batch marker. The Wort tank, the batch and the Fermented tank are the vessel's record in its movableData
  (`tpvVessel`, `TraditionalPreservationVinegarVessel.lua`), stepped by the World; the batch's work is an age on the
  alcoholic ledger, as the floor's heaps. Right-click submenu: Pour Wort, **Pitch Yeast** (a full packet on you, the
  tank's whole buckets as before), Draw Off Wort, Pour Away the Wort, Draw Off Fermented Wort, the hose, and **Vessel
  Info** (TP Core's InfoWindow: Wort, Batch and Fermented bars, place, rate, a Pitch Yeast button). Batch times are
  unchanged (`tools/simulate.lua` matches its golden).
- **Top Up the Batch** (user): wort poured in while a batch works joins it, up to 20 L, its progress shared out over
  the new volume (10 L into a 10 L batch half done is 20 L a quarter done).
- **Pour Away the Batch** replaces vanilla's Cancel (user): the yeast is in, so nothing comes back, and it asks yes or
  no first (TP Core's `UI.confirm`). Fermented wort is never poured away, only drawn off or pumped.
- **Draw Off Wort** (user): waiting wort comes back out of the tank into empty containers, keeping its age.
- `TPV.vessel()` and `TPV.batch(litres, pct)`; `TPV.wort` and `TPV.fermented` set the record; the ferment kit has a
  second bucket of wort to top up with and an empty one. Old vessels' tanks and runs don't carry over (no migration).
- Guide: the cask's Info is picked from its menu (a left click hasn't opened it since 0.2.38).

## 0.2.41
- **The Malting Floor off CraftLogic** (ROADMAP section 12): no crafting window and no Malt Grain recipe. Each Steeped
  Grain is its own heap on its own clock (the floor's record in its movableData, `tpvFloor`), so a new heap goes down
  beside heaps already sprouting. Right-click menu: Spread Steeped Grain (One / All), Take Done, Take Everything Off,
  Floor Info (TP Core's InfoWindow: a row a heap, the buttons, the drop square). Green Malt ages from the hour its heap
  was done; a heap taken off part way comes back as Steeped Grain that keeps its sprouting. The Farming XP still comes
  once for heaps done together. A floor holding anything can't be picked up. Malting times are unchanged
  (`tools/simulate.lua` matches its golden). `TPV.floor()` lists the nearest floor's heaps. Old floors' slot contents
  don't carry over (no migration).

## 0.2.40
- **Hand recipes work from the floor** (series recipe audit, 2026-11-19): every hand recipe but Packing has
  `CanBeDoneFromFloor`, so its inputs aren't carried into the inventory first (vanilla moves them otherwise): Steep Grain, Mash Malt (its 10 L bucket stays where it is), Strain Mash, Bottle Vinegar.

## 0.2.39
- **Info in the main menu too** (user, session 53): every station's Info row is also at the bottom of the main right-click menu, besides its submenu (TP Core's `UI.topInfo`). Cask Info.

## 0.2.38
- **Info windows open from the right-click menu only** (user, session 53): a left click on a station is vanilla's again, as for every vanilla workstation (a container opens its loot window). Cask Info is in the cask's submenu.

## 0.2.37
- **Aired rooms** (2026-11-19, TP Core 0.1.15): vessels and the cask read TP Core's new place temperatures (a shut
  room follows the last three days and is stuffy in summer; a September ferment indoors 10 to 93 days where it was 10
  to 20). `tools/season_report.lua` and `simulate.lua`: an aired room column (was loft). Needs TP Core 0.1.15.

## 0.2.36
- **Five places** (2026-11-19, TP Core 0.1.14): TP Core has no Enclosed place any more, so `TPV.weather()` has no
  shed; the guide's console table follows. Nothing else changes in game.

## 0.2.35
- **(Fermenting) on its own line** (2026-11-18): the Wort column's title stays Wort and (Fermenting) shows on a second line under it while a run ferments (Wort (Fermenting) was too long for the column). Both tank columns keep the line, so their bars line up. The 0.2.34 bar fix: the column finds its bar through the table cell's element.

## 0.2.34
- **Wort (Fermenting)** (2026-11-18): while a run ferments, the vessel's Wort column is titled Wort (Fermenting) and its bar shows the run's wort (a display container of its own, client only), and the info block's Wort row reads Wort (Fermenting) with the run's litres; both bars read empty before. Back to Wort and the tank when the run ends. test_stations.

## 0.2.33
- **Grain's season in the guide** (2026-11-16): Quick Start, the intro and Tips now say grain is sown August to October (best in September), that looted seed packets are grain too (5 each; 48 for a full batch is about 10 packets), and to malt while malting is in season; were "Autumn: grow barley" and "Malt the whole harvest in autumn" (vanilla 42.22 sows grain August to October). Guide 4 only; nothing changes in game.

## 0.2.32
- **Wort (Fresh) and Wort (Soured)** (2026-11-16): anything that goes off shows *(Fresh)* in its good state, as milk does, and soured wort reads as soured milk does; were Wort and Sour Wort. Fluid names only (`MaltWort`, `MaltSourWort` unchanged). README, guide 4.

## 0.2.31
- **Naming sweep** (2026-11-16, TP Core's DEVGUIDE "How code is named"): the cask's saved table is `caskModData` (`V.caskModData`, was `caskState`); wort's `V.WORT_FLUID_KIND` and `V.WORT_PROCESS`, the runs' `process`; a pump choice's `fill`; the window's `caskView`. Tests and golden results unchanged; nothing changes in game. Saved keys follow TP Core's renames (`workHours`, `marks`, the Smokehouse stack's hours): pre-release, an old test save's stations read as new, so test on a fresh save.

## 0.2.30
- **Wraps through TP Core's `Wrap`** (2026-11-16): the vessel's tank columns, output preview and station icons go in late and guarded; Craft's refusal on the vessel is a TP Core `UI.craftRefusal` layer (it shared `startCraft` with TP Core's slot rules). Same refusals, nothing changes in game. test_stations checks it.

## 0.2.29
- **Pump refusal keys as constants** (2026-11-16): `V.PUMP_REFUSALS` (TP Core's DEVGUIDE "Translation keys"). Same keys, nothing changes in game.

## 0.2.28
- **Guide** (2026-11-15): the starter before a full batch is 7 L (6 L falls just short of the mother's 25%), about 23 days to 100% (was 6-7 L, 21 days), 4 L and about 19 days before a half batch; the Yearly Plan malts best in October indoors, in a loft or a basement, poorly in April (8 to 12 days) and in October's open air (7 to 9). Nothing changes in game.
- **Guide shortened** (2026-11-15): the loft points to TP Core's guide; repeated tips, a secret and margin notes cut; `TPV.fast` no longer names `V.TEST_HOURS`. Nothing changes in game.
- **README says what is** (2026-11-15): no version tags or dev-machine paths; the 0.2.8 mash bucket note dropped (no such code). Nothing changes in game.
- **Docs** (2026-11-15): decisions in this CHANGELOG are stated plainly, without attributions. Nothing changes in game.
- **README** (2026-11-15): its heading names 0.2.28 (was 0.2.16), as mod.info does.
Refactor with TP Core's Stone Hearth split (2026-11-15): the mash bucket is stove food through `StoneHearth.cooksOn`. Nothing changes in game.

## 0.2.27
Refactor with TP Core's names (2026-11-15): TP Core's `Hearth` is `Fire`; the place by a fire is `Fireside` (the season report's line reads Fireside indoors). Nothing changes in game.

## 0.2.26
Refactor with Yeast's (2026-11-15): the popups and the info block read a batch's recipe hours through TP Core's `Weather.recipeHours` (each wrote `getRecipe():getTime() / 3600`). Nothing changes in game; tests and golden results unchanged.

## 0.2.25
Refactor (refactor pass step c, Vinegar): nothing changes in game. **TP Core's helpers:** every greyed menu row with its reason goes through `UI.disable` (`disableWith` and eight hand-set rows gone); the bottle, the hose and the jar leave through `Action.removeItem` (TPBottleVinegar, TPVinegarHose, TPVinegarMother's `swap`); litres are written by `UI.litres` directly (the local `litresText` is gone); `Container.ml` rounds the tank's and a poured container's millilitres; the debug fill menu picks its item with `UI.firstSelected`. **Say it once:** the cask's notes (crowded, starter), its status where it stands, the carried-fluid search and the World's track are each one local helper in the UI; the Bottles file's Crafted Bottle walk is one. `KINDS` names the rate functions directly. **Named:** `V.STRAINED_BUCKET`, the strained wort from `V.BUCKET_ML`, `V.VINEGAR_ITEM` in TPBottleVinegar, the mother's `PLAIN_JAR`, `V.POUR_MOST_LITRES` (pour and pump), `MOTHER_ICON`. A run's place before its World first sees it is TP Core's `Weather.NEW_RUN_PLACE` (the open air, as before). **Pre-release leftovers gone:** a run's `sheltered`, `mother`, `lastOpen` and `lastSheltered`, a cask's `vinegarMl`, `lastOpen` and `lastSheltered`, and their tests; `V.onBottled` no longer guards for a test's missing recipe data (the test gives one). **New console command `TPV.kit(kind)`**: `build` (all three stations), `malt`, `ferment`, `cask`, or `all`; `TPV.kit()` lists them. The console requires the Bottles file it uses. test_console checks the kits. Tests and golden results otherwise unchanged. In-game step 160 of TP Core's `TESTING_GUIDE.md` (INGAME_PASS 159).

## 0.2.24
A spare Crafted Bottle taken back leaves the hands: `V.returnBottles` takes it out through TP Core's `Action.removeItem` (vanilla's `Remove`, which also empties the hands; was `DoRemoveItem`). test_vinegar's stand-ins have `Remove`. In-game step 158h of TP Core's `TESTING_GUIDE.md`.

## 0.2.23
Refactor with TP Core's Weather.lua tidy (2026-11-14): the malting, alcoholic and acetic rates are `Weather.rate` (the local `scaled` is gone). Nothing changes in game; tests and golden results unchanged.

## 0.2.22
**No station in front of a door** (after TP Core's in-game step 146b, where an Orleans cask went up in front of a Stone Hearth's mouth): the Fermentation Vessel, the Malting Floor and the Vinegar Cask can't be built or put down on the tile in front of a door (TP Core's `Doors`): their build recipes ask `TraditionalPreservationCore.doorFits`, and `UI.keepDoorsFree(Tiles.STATIONS)`. In-game step 147 of TP Core's `TESTING_GUIDE.md` passed (INGAME_PASS 146).

## 0.2.21
Refactor with TP Core's Hearth.lua split (2026-11-14): `V.placeTemperature` is `Weather.placeTemperature` (TP Core dropped the `Hearth.placeTemperature` alias). Nothing changes in game; tests and golden results unchanged.

## 0.2.20
Guide: the Bucket of Mash heats on any stove or fire, and shows as the pot in TP Core's Stone Hearth (2026-11-14).

## 0.2.19
The Bucket of Mash is TP Core's stove food (`Hearth.cooksOn`): the Stone Hearth sets its pot in the hole while it heats. Needs this TP Core (the Stone Hearth hub, step ii).

## 0.2.18
- **Docs regenerated** (2026-11-13): the README's season, wort and fire-outside tables, the Brewer's Almanac (first bottles from `tools/simulate.lua`), the Yearly Plan and the Workshop text from `tools/season_report.lua`; the fire's 28 C is indoors only; the floor stops at 0 C, the vessel and cask at -3 C (*Paused here (frozen)*).
- **Frozen stages pause** (realism pass L6 and L7): the malting floor's wet grain stops at 0 C and below, the vessel's ferment and the cask's souring at -3 C and below (`V.FREEZE_C`: alcohol and acid keep them liquid a little longer), through TP Core's `Weather.frozen`, on Forgiving, Normal and Harsh alike; Off still ignores the weather. Paused, not killed: they go on once thawed. The 0.02 floor holds above freezing only. January malting outdoors takes about 83 days to the malt (was 69); first bottles from a January start move a day or so. The popups, the info block and the cask's window say *Paused here (frozen)* instead of a time left (`V.caskStatus` gives no hours while frozen). Goldens re-recorded (season report, simulate). Tests in `test_vinegar.lua`. In-game step 118 of `TESTING_GUIDE.md`.

## 0.2.17
- **The realism pass's Core part reaches the floor, vessel and cask** (TP Core, 2026-11-13): an unheated room or loft is 2 C warmer in the cold months; a fire under an open roof or in the open warms the air it stands in instead of holding 28 C (indoors unchanged). `tools/season_report.lua` gains a by-month table for fires outside (a January ferment: 19 to 37 days by a porch fire, 29 to 56 by a campfire; 11 indoors). Tests in `test_vinegar.lua` follow the warmer room. The guide's tables wait for the vessel's and cask's frozen stop (ROADMAP, the curve edits), to be regenerated once.

## 0.2.16
- **Wort that sours** (from the realism pass): wort waiting for the yeast becomes **Sour Wort**
  (new fluid `MaltSourWort`, drinkable, a little unhappiness) in 2 days at 20 C, 1 at 30 C, about 5 in a cool cellar,
  never while frozen (`WORT_CURVE`, `V.WORT_SOUR_HOURS` 48). Buckets and containers age through TP Core's
  `FluidAgeing` (`V.WORT_SPEC`); the vessel's Wort tank keeps its record on the vessel (`V.ageTank`, `V.tankAge`).
  The vessel refuses sour wort (Craft says why, Pour Wort is greyed), **Pour Away the Wort** empties the tank, the
  info block shows "sours in about". Pitched wort is safe; a cancelled run gives its wort back with its age;
  fermented wort keeps. Sandbox **Wort sours** (on). `TPV.ageWort(hours)`; `TPV.weather()` shows the `wort` rate;
  `tools/season_report.lua` prints a "Wort sours" table. Tests. README's simplification on souring loss said a
  fifth: now a tenth, as 0.2.15 made it.

## 0.2.15
- **The Yearly Plan** (guide chapter 15): malting, fermenting and souring as the game's planting seasons: season, best and poor months, out of season, where and how long at best (fermenting and souring from `tools/season_report.lua`; malting at the month's mean, marked "about"), and the fire, embers and powered room for any month. The Tester's Toolkit is now chapter 16.
- **Docs pass, sweep step G** (2026-11-12): the guide describes the Malting Floor's window; `TPV.weather()` lists the loft and *In a shed*; README season table from the tool with Loft columns, the grid, a fire and embers; the room-heating caveat (README, Workshop text) says the grid and a fire count; Workshop text names Fish & Meat.
- Needs Build 42.22 or newer (`versionMin`, was 42.20: everything is checked on 42.22). Workshop text (sweep step F). The guide gives a powered room's times (22 C: ferment 10 days, first
  cask 35).
- **Souring loses a tenth to the air, not a fifth** (2026-11-12, after the realism pass: a breathing cask
  loses a few percent to a tenth). `V.ACETIC_LOSS` 0.1: 19 L of fermented wort gives about 17.2 L, 17 bottles, 85
  jars' worth (was 15.5 L, 15 bottles, 75 jars). The days to the first bottles are unchanged. Test, simulation
  golden re-recorded, guide, Collection guide, README, Workshop text.

## 0.2.14
- **On TP Core's shared modules** (2026-11-12): bottles come back through Core's `Handcraft` (in place of the mod's
  own wrap of `ISHandcraftAction.performRecipe`), a malting or fermenting run catches up through Core's
  `Hearth.catchUpRun` and `Hearth.updateRun`, and casks and stations in reach are found with Core's `Station.near`.
  One thing a player may see: **Bottle Vinegar from the crafting menu draws from the nearest ready cask**, where it
  took the first one the search met. In-game steps 10 and 101 of `TESTING_GUIDE.md`.
- Guide (2026-11-12): checked line by line against the code. The hose comes back on Detach (which wants the pliers
  again); Empty Cask is described; the first-bottles table has a Loft column; Spent Grain's keeping; whole chapter
  numbers (the Brewer's Notebook is chapter 11), a Credits page.


## 0.2.13
- **TP Core's loft** (2026-11-12, consistency sweep step H): a floor, vessel or cask in the top storey reads the
  loft's temperature: the first cask sours 3 to 5 days sooner there, and the first bottles come 4 to 5 days sooner
  from a January, April or October start. Season report and simulation have a loft column; goldens re-recorded.
  README, guide, Workshop text.

## 0.2.12
- Guide: no emojis (2026-11-12): the decorative bullets and margin-note marks are gone, warning signs read **Warning:**.
- **Info in the Malting Floor's and Fermentation Vessel's windows** (2026-11-12, consistency sweep step E, TP Core's
  StationInfo): the place, its temperature and the stage's working rate there (malting or alcoholic), the running
  batch's bar with its time left, and what is waiting or finished; the vessel also lists its Wort and Fermented tanks.
  The cask keeps its Info window.

## 0.2.11
- **The cellar runs a month behind** (2026-11-12, TP Core): a basement follows the ground, about 5 C from January to
  March and 13 C from July to September: cooler than a room until August, warmer in the autumn (a vessel started there
  in September ferments in 16 to 20 days). The season report and simulation start from a long-running save's weather
  and read 30-day months (each month's forecast also held the 10 days before it, which stretched the old tables):
  first bottles in January day 170 / 182 / 230, July day 65 / 53 / 88. Guide almanac, README, Workshop text.

## 0.2.10
- **By a fire** (2026-11-12, consistency sweep step C): the Malting Floor, Fermentation Vessel and cask work at 28 C
  within 2 tiles of a lit fire, 24 C by banked embers, for as long as the fuel lasts (`V.notePlace`,
  `V.updateCaskAt`; a cask notes its place in its state). TP Core's new places: an unheated room follows the season
  (22 C while the grid is on), a basement swings a third as far, so vinegar is a summer job without a fire.
- **Heat harm dropped**: the game's climate never passes 35 C. `HEAT_HARM_ABOVE`, `HEAT_LOSS_PER_HOUR`,
  `MAX_HEAT_LOSS`, `V.heatLoss`, the popup's Heat Damage line are gone; old saves' `ledger.heat` and runs' `heat`
  are left unread. The "steady" basement wording is gone too. Season report (basement and fire), simulation, README,
  guide almanac, Workshop text, DEVHELP.

## 0.2.9
- Debug console (2026-11-12, consistency sweep): `TPV.here()`, as the other mods have. DEVHELP, guide.

## 0.2.8
- Docs (2026-11-11 pass against the code): the README no longer says a forged bucket comes back plain (fixed in
  this version; a wooden bucket was never accepted) or that the installed copy runs test timers; the starter
  table's 6.5 L row starts at 25%; the Skills table lists the stations' Carpentry XP; `test_console` is listed.
  No change in play.
- Fixed: a Vinegar bottled into a wine bottle (or any bottle but a Crafted Bottle) gave back a Crafted Bottle when a
  hand craft such as Make Jar used it up. The game's own Crafted Bottle is now swapped for the bottle it was filled into.
- Menu icons: pour and draw-off rows show each container with its fluid's colour, bottle rows the bottle as the
  inventory draws it, and Cask Info has the cask's icon.
- Balance (series pass, F1): Fermentation Vessel and Vinegar Cask need a saw, kept (staves are sawn). Steep
  Grain gives Cooking 3 (was 2).
- Internal: new `tests/test_console.lua` loads the debug console (TPV) and calls every command, so one can't
  break unseen.
- New: with more than one cask in hose reach, Attach Hose to Cask opens a list of them, nearest first, each with
  its status line (litres, how far soured, mother), and you pick one. With one cask it works as before.
  `V.casksForHose` replaces `V.caskForHose`.
- Changed: pouring fermented wort into a cask by hand brings the cask up to date first, as pumping does, so the new
  wort doesn't count souring time from before it arrived.
- Changed: clicking a cask built this session starts tracking it, as its menu does. Cask Info is TP Core's info
  window now: one info window at a time across the series, refreshed twice a second instead of every frame.
- Changed: every timed action honours the debug cheat for instant actions (only the hose did).
- Internal (core consolidation, review group C): the menu helpers, the pick-up block, the click handler, the
  station lookup (`V.stationKind` is the core's `Station.kinds`), pouring times, the sensitivity scale and the
  season mean are TP Core's; console lines go through the core's `Log` (debug mode only). Timed actions are named
  `TP...` (were `IS...`), file and class. Removed `V.spriteIndex`, `V.inHoseReach`, `V.SENSITIVITY_SCALES`.
- Fixed: a Forged Bucket used for Mash Malt came back from Strain Mash as a plain Metal Bucket. The bucket's kind
  is now noted on the mash (TP Core's `Container`, new hook `onMashed`) and Strain Mash gives back the bucket that
  went in, with the wort in it. Mash made before this gives a plain bucket, as before.
- Fixed: Farming XP for a finished malting was usually lost when the run ended while you were away. Whether a
  floor is running is now kept on the floor itself (`vinegarMaltBefore` in its modData), not in the tracker's
  entry, which is forgotten when the area unloads.
- Fixed: Pump to Cask ran from wherever you right-clicked. You now walk to the vessel first, and a pump queued
  behind a Detach Hose no longer pumps (`ISPumpVinegarWort:isValid` checks the hose on both ends).
- Fixed: the cask's and vessel's menus answer vanilla's controller probe (`ISWorldObjectContextMenu.setTest()`), so
  a controller gets the interact prompt on them; the probe no longer brings the station up to date.
- Internal: `V.sour` stops if a step gains nothing, so rounding can never leave it looping.
- Docs: README and Workshop text say the mod needs TP Core (they said "no other mods").

## 0.2.7
- **Requires TP Core** (`TraditionalPreservationCore`), the shared Traditional Preservation mod: subscribe to it
  too. Vinegar no longer carries its own copy of the shared core (weather, places, station tracking, popups and
  slot rules) and loads TP Core's instead. Same code, same rules and timings; saves keep every vessel, cask, malting
  floor and hose as they were.
- Internal: the synced core copies name the core's new source path (TP Core is now a mod). Comment line only.
- Internal: the synced core copies name the core's new source path (TP Core is now a mod). Comment line only.
- Internal: the shared core's folder is now `TraditionalPreservationCore` (was `_tpcore`): comments and test
  paths only. No change in play.

## 0.2.6
- Art: the Malting Floor stands on two low battens, so it no longer seems to hover above the floor.

## 0.2.5
- Internal: comments on the public functions that lacked one, and an updated copy of the shared core
  (comments only). No change in play.

## 0.2.4
- Internal: the stations' slot rules (adding, green border, refused-drop message) run on the shared core's
  `UI.slotRules`. Same rules, same messages.

## 0.2.3
- Performance: the weather ledger is checked for missing totals once when the save loads, not every time a batch,
  cask or popup reads it.
- Internal: recipe times are set through the shared core (`Weather.setRecipeHours`). No change in play.

## 0.2.2
- Internal: tile numbers come from a `Tiles.lua` the art builder writes, instead of hand-kept numbers. Same art.
- Internal: dropped aliases of core values that only the tools and tests used.

## 0.2.1
- Fixed: a vessel, cask, malting floor or hose in a chunk that had just unloaded could still be written to (run and
  hose state), so the change was lost or went to a stale chunk. Stations are now checked against the live cell.
- Fixed: Cask Info closes when its cask unloads.
- Internal: runs on the shared Traditional Preservation core (weather ledger, station tracking, popups).
  Same brewing and souring times; saves carry over unchanged.
