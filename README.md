# FarSight: New Player Guide

FarSight lets you play World of Warcraft with a game controller and speech. This guide covers how to drive the game with FarSight. It assumes you know, or are learning, World of Warcraft itself. This is an open beta. Things will break, and when they do, telling us is the most helpful thing you can do. Section 11 says how.

## 1. Getting started

**What you need:**
- Windows 10 or 11, 64-bit.
- World of Warcraft is Blizzard's paid game, and FarSight makes it accessible, not free. So you need a World of Warcraft account with the current expansion, World of Warcraft: Midnight, and an active subscription, both from Blizzard's Battle.net shop. Then get the 3.3.5a game client. We recommend ChromieCraft: search for it, and go to the Downloads page on its website. FarSight sets the server for you, so you don't need to change anything in the client.
- About half a gigabyte of free space for FarSight, plus room for its logs, which grow while you play.
- 8 GB of memory recommended.
- An internet connection the whole time you play. FarSight checks for updates every time it starts, and the game runs on our server.
- Any graphics will do. FarSight's own voice uses your graphics card when it can, and your processor when it can't.
- A screen reader is optional. FarSight speaks through NVDA or JAWS when one is running, and with its own voice when none is.

The installer also adds Microsoft's Visual C++ runtime, which can bring up one Windows permission prompt. Nothing else needs administrator rights.

1. Download FarSight-Setup from the Releases page of this repository.
2. Run FarSight-Setup and answer the prompts. Choose Create a new account, then type the username and password you want, and setup makes your account for you. Pick a password you don't use anywhere else. It also asks for a speech speed for when no screen reader is running, and the folder your World of Warcraft client is in.
3. Plug in your controller before you start.
4. Start the game from the FarSight shortcut. It downloads the newest FarSight, opens the game and logs you in. It updates itself whenever there's a new build.
5. After you log in, you're at character select. Press D-pad up or down to hear your characters one at a time, for example "Velara, level 55 Blood Elf Death Knight, Horde. 1 of 3." Press X to enter the world with the character you just heard. Press Triangle to make a new character. If you don't have any characters yet, D-pad up or down tells you so.

---

## 2. The four control modes

Buttons are named the PlayStation way: X, Circle, Square and Triangle for the face buttons, L1 and R1 for the bumpers, L2 and R2 for the triggers, and L3 and R3 for clicking the sticks.

FarSight has four control modes, and you switch between them with the triggers:
- **No trigger held: general mode.** Moving around, interacting with the world, and using menus.
- **Hold the right trigger, R2: class mode.** Your class abilities are on the face buttons and the D-pad.
- **Hold the left trigger, L2: combat mode.** This is your action bar.
- **Hold both triggers: quest mode.** Track quests, go to quest objectives, and loot.

In every mode, the bumpers, L1 and R1, cycle through nearby targets, and pressing both together grabs the nearest one. Which targets depends on the mode: friendlies in general mode, enemies in class mode, whatever is attacking you in combat mode, and quest targets in quest mode.

Press Start and Back together at any time to turn on query mode. Every button then tells you what it does instead of doing it. Press Start and Back together again to turn it off.

There's also a short spoken tutorial: press Start, then Game, then Tutorial.

---

## 3. Moving and looking around

**The left stick moves you.** Point it in a compass direction, with up as north, and your character turns that way and walks.
- **Relative movement**, in Start, then Gameplay, makes up on the stick mean "toward your target" instead of north while you're locked on.

**The D-pad, while you have a target or a route.** Up walks toward it, down walks away, and left and right strafe, for as long as you hold them. With nothing targeted and no menu open, the D-pad does nothing, except when you're flying: then up climbs and down descends.

**Following a route.** Once you've asked for a route, hold D-pad up and FarSight walks you from waypoint to waypoint. It takes you on and off boats and zeppelins, through portals and onto lifts, and it jumps gaps and drops off ledges for you where the route needs it. Let go of D-pad up to stop. If you get stuck while following a route, press Circle: it steps you toward open ground and finds a new route. This only works while you're on a route.

**The right stick is your scanner.** Point it in a direction to hear the nearest creature, object or corpse that way. Corpses say what you can do with them: lootable, skinnable, or a quest corpse. Let the stick return to the middle, then point again, to hear it again.

**Jumping.** Click the left stick, L3, with the stick at rest. With nothing targeted, X also jumps, and in water, holding X swims you up.

**Walk mode.** L2 plus Start cycles walk mode: auto walks the last few yards of each approach, on always walks, and off always runs.

**Edges and getting stuck.** With fall detection on, you hear a warning tone as you near a drop, and you're stopped before you go over. A looping sound means you're pushing against something and not moving. Fall detection can be turned off in Start, then Gameplay.

---

## 4. General mode: targets and interacting

Nothing held.

- **L1 and R1:** cycle nearby friendly people, creatures and objects you can use. Both together selects the nearest.
- **Right stick, then R3:** lock on to the last thing the scanner named. R3 with the stick centred unlocks.
- **Triangle:** your target's name, distance and direction.
- **Square:** build a route to your target. Press it again while walking to stop.
- **X:** act on your target: talk, loot, open, gather or use it. With nothing targeted, X jumps.
- **Circle:** deal with the nearest thing around you. It loots a corpse in reach; otherwise it skins, mines or picks herbs if you have the profession; otherwise it tells you where the nearest one is. While you're walking a route, Circle is the unstuck button instead: it steps you toward open ground and finds a new route.
- **Back:** open the minimap.
- **Start:** open the Start menu.

---

## 5. Class mode: hold R2

- **Face buttons and D-pad:** eight class abilities, chosen for your class and talent spec. Change any of them in Start, then Abilities, then Class bar. Besides your spells, a slot can hold readouts like health, resource, experience or threat, and actions like smart attack, run away, eat or drink, and mount.
- **Paladins and Shamans:** the D-pad works in modes. D-pad down switches mode: seals, auras and blessings for a Paladin, or earth, fire, water and air totems for a Shaman. Left, up and right cast that mode's first, second and third option.
- **Leveling mode,** in Start, then Gameplay, puts attack, health, run away and resource on the four face buttons. Turn it off and your own bar comes back.
- **L1 and R1:** cycle enemies. Both together selects the nearest enemy.
- **Right stick, then R3:** pick a control scheme, such as Class or Party, and switch to it.
- **With a menu open,** R2 and a face button does that menu's extra actions, like repairing at a vendor.

---

## 6. Combat mode: hold L2

**Your first fight.**
1. **Pick an enemy:** hold R2 and press L1 or R1 to step through nearby enemies, or both together for the nearest. You hear each one's name, level, distance and health, for example "Mottled Boar, level 2, 12 yards, 100 percent health."
2. **Attack:** hold R2 and press X. Smart attack uses melee up close and your ranged weapon from a distance, and pressing it again never stops it, so press as often as you like. Your class's spells are on L2, as below.
3. **How it's going:** press Triangle, with no trigger held, to hear your target's health and distance again. Hold R2 and press Square for your own health, or R2 and Triangle for your mana, rage or energy. When it dies, you hear "Target dead."
4. **If it goes badly:** hold R2 and press Circle to run away. Press it again to stop and turn back.

- **X, Circle, Square and Triangle:** action bar slots 1 to 4.
- **D-pad up, down, left and right:** action bar slots 5 to 8.
- **L1 and R1:** cycle whatever is attacking you. Both together selects the nearest one.
- **Left stick:** the item wheel. Point it to hear a bag item; L3 uses or opens it.
- **Right stick:** the loadout wheel. Point it to hear your loadouts; R3 makes that one active.
- **Start:** walk mode, as described in section 3.

**Beginner mode,** in Start, then Gameplay, makes each button say what it does as you press it.

---

## 7. Quest mode: hold both triggers

- **D-pad up and down:** move through your objectives list. Besides your quests, it holds your corpse when you're dead, a place you've picked as your destination, an escort you're on, achievements you track, and the steps of a dungeon in order, boss by boss.
- **D-pad left and right:** move through the objectives of the entry you're on.
- **Triangle:** read where that objective stands.
- **Square:** build a route to it.
- **X:** use that quest's item. When you're dead, X releases your spirit. As a ghost standing at your corpse, X brings you back to life.
- **Circle:** loot every corpse nearby.
- **L1 and R1:** cycle the creatures and objects your quests need. Both together selects the nearest.
- **Right stick:** a dial of the named places in your zone. R3 picks the one you're on as your destination; then Square walks you there.
- **Left stick:** a dial of the capital cities. L3 takes you to the one you're on, boats and portals included.
- **Back:** your party.
- **Start:** a menu for the player you've targeted: invite, trade, duel and more.

To hide a quest you don't want in your objectives list, open it in the quest log and press R2 and X. It stays hidden until you show it again.

---

## 8. Finding your way

- **Start, then Map:** lists of regions, points of interest, flight masters, docks, dungeon entrances and unexplored areas, plus your coordinates. X targets a place, then Square, in general mode, walks you there. Flight masters you haven't found yet are listed as "Flight master, unexplored", which is a good way to find towns. Triangle zooms out to your continent, then the whole world, and Square travels to the zone or region you're on.
- **The minimap, on Back:** nearby things by kind. Up and down change the kind, left and right go nearer and farther, X targets it, Square walks you there, and Triangle refreshes the list.
- **Long trips:** a route to another continent plans the whole journey, boats and portals included. On a dock, it waits for the boat and walks you on.
- **Dungeons:** inside a dungeon, your objectives list walks you through it in order, from boss to boss, including doors and other things you have to use on the way.

---

## 9. The Start menu

Press Start. Up and down move, X opens or picks, and Circle goes back. The sections are:
- **Quest log** and **Inventory.**
- **Character:** character sheet, pet, experience, talents, reputation, currency, buffs and debuffs, titles and achievements.
- **Meters:** damage done and taken, healing, deaths, kills and more.
- **Gear:** equipment, durability, ammunition, glyphs and equipment sets.
- **Abilities:** spellbook, professions, class bar, pet bar, mounts, companions, vehicle and proc bar.
- **Social:** friends and guild, chat, whisper, Dungeon Finder, message log, battlegrounds, arenas, emotes and reset instances.
- **Navigation:** minimap ping and resets for navigation and explored places.
- **Map:** see section 8.
- **Gameplay:** on and off switches, such as leveling mode, beginner mode, combat messages and fall detection.
- **Controls:** the FarSight on and off switch, control schemes, the party loadout and main menu controls.
- **Audio:** speech settings, sound volume, and on and off switches for FarSight's sounds: the quest bell, turn-in chime, gather chime, target cast cue, own cast roll and enrage cue.
- **Calendar:** time of day, world events and the month calendar.
- **Feedback:** leave a comment, or report a problem with a quest.
- **Game:** help, the tutorial, the character creator, deleting a character, logging out and exiting.

---

## 10. Menus and screens

While a screen is open, its buttons drive the screen, not the world. Combat mode still works, so you can always fight. Every screen tells you its controls when it opens.

**In every screen:**
- **D-pad:** move around.
- **X:** the main action.
- **Circle:** back, or close.
- **Triangle:** details on what you're on.
- **Square:** a second action, which differs by screen.
- **R2 and a face button:** that screen's extra actions.
- **L1 and R1:** switch between open screens.
- **Anything that deletes, leaves, resets or destroys** asks you to press again to confirm.
- **Query mode,** Start and Back together, tells you what each button does in the screen you're in.
- **Typing:** where a screen asks for text, like a chat message or a letter, you type it on the keyboard and press Enter, or Escape to cancel. A new character's name can also be entered with the controller: up and down for letters, X adds one, Square takes one off, Triangle spells it, Start finishes and Circle cancels.

### Quests

- **Quest log** (Start, Quest log): up and down move through your quests, grouped by location, each location starting with a heading. Left and right move between a quest's title, objectives and rewards; on a heading, they jump to the previous or next location. X opens a quest's full text. Square abandons it, after asking. Triangle reads it again. R2 and X hides the quest from your objectives list and the quest bumpers, or shows it again, and it stays that way when you log in. X on a location heading hides that whole location's quests until you next log in.
- **Quest text** (talking to a quest giver, or X in the quest log): up and down and left and right move through its sections. X accepts the quest, or turns it in. Square chooses your reward when there's a choice. Triangle gives a reward's details. Circle goes back.
- **Talking to someone** (a menu of choices from a character): up and down choose, X picks, and Circle closes.

### Your character

- **Character sheet** (Start, Character): up and down move through your stats, left and right change group. Triangle explains a stat, with the numbers behind it. Square opens your equipment.
- **Pet** (Start, Character, Pet): up and down for details, X acts on the row you're on, such as feeding, renaming or your pet's talents, and Triangle reads it again.
- **Talents** (Start, Character, Talents): up and down move, left and right change tree. X spends a point. Triangle reads the talent. Square jumps to the talent it needs first, and R2 and Triangle to the one that needs it. R2 and X tells you how many points you have left. R2 and Square resets all your talents, which costs gold.
- **Reputation** (Start, Character, Reputation): up and down choose a faction. X reads it again, Square tracks it, and Triangle describes it. R2 and X declares war or makes peace, and R2 and Square moves it to inactive or back.
- **Currency** (Start, Character, Currency): X tracks a currency, and Triangle describes it.
- **Buffs, debuffs and your target's auras** (Start, Character): up and down move through them. X cancels one of your buffs. Triangle gives details, and Square goes back through ones that have worn off.
- **Titles** (Start, Character, Titles): up and down choose, and X wears it. "No title" takes yours off.
- **Achievements** (Start, Character, Achievements): up and down choose a category, X opens it, and Triangle switches between achievements and statistics. Inside a category, X gives an achievement's details, Square tracks it in your objectives list, and Triangle filters between all, completed and incomplete.
- **Meters** (Start, Meters): up and down move through the people, and right opens one person's abilities. Triangle switches the view, Square refreshes, and X resets the meters.

### Gear and items

- **Inventory** (Start, Inventory): up and down change bag, left and right move through it. X uses or equips. Square picks an item up, and Square on another spot swaps them. Triangle gives details. R2 and X reads your money, R2 and Square splits a stack, R2 and Circle sorts your bags, and R2 and Triangle destroys the item after you confirm.
- **Equipment** (Start, Gear, Equipment, or Square on the character sheet): up and down move through your slots. X takes an item off, Square picks it up to swap rings, trinkets or weapons, Triangle gives details, and right opens its gem sockets.
- **Gem sockets:** up and down move through the sockets, and the last entry is the socket bonus. X chooses a gem from your bags, then X again puts it in. Replacing a gem asks twice, because the old one is destroyed. Triangle gives details.
- **Using an item on another item,** such as an enchant: up and down choose the item, Triangle gives details, and X applies it.
- **Gear durability** and **Ammunition** (Start, Gear): read out how worn your gear is, and what ammunition you have.
- **Glyphs** (Start, Gear, Glyphs): left and right switch between your glyph slots and your glyphs. X applies or removes one, and Triangle gives details.
- **Equipment sets** (Start, Gear, Equipment sets): up and down choose, X puts a set on, and Triangle reads it slot by slot. R2 and X saves what you're wearing as a new set, R2 and Triangle re-saves a set, and R2 and Circle deletes one.
- **Loot** (when you loot): up and down move, X takes an item, Square reads the list again, and Triangle gives details.
- **Books and letters:** left and right turn the pages, and X reads the page again.

### Abilities

- **Spellbook** (Start, Abilities, Spellbook): move through your spells. Triangle gives the full details. X puts a spell on the action bar slot you picked. R2 and X opens a profession's crafting. R2 and Square makes a new loadout, R2 and Circle deletes one, and R2 and Triangle empties the slot you're on.
- **Professions** (Start, Abilities, Professions): up and down choose, and X opens its crafting. R2 and Square unlearns a main profession, with every recipe in it, after asking you to press it again.
- **Crafting:** up and down move through the recipes. X crafts, and Triangle gives the item's details. R2 and Square sets how many one press makes, and R2 and Triangle crafts all you can.
- **Class bar** (Start, Abilities, Class bar): up and down pick a button, left and right pick what it does, Triangle describes it, and X assigns it. R2 and Triangle puts the whole bar back to its defaults.
- **Pet bar** (Start, Abilities, Pet bar): left and right move through your pet's abilities. X uses one, Square turns its autocast on or off, and Triangle says what it does. R2 and X makes it your pet's special ability. D-pad down hides or shows your pet on the scanner.
- **Mounts** and **Companions** (Start, Abilities): up and down choose, and X summons it. On mounts, the first entry dismounts you when you're riding.
- **Vehicle** (Start, Abilities, Vehicle): up and down choose a seat or leaving, and X takes it.
- **Proc bar** (Start, Abilities, Proc bar): up and down pick a sound and play it, left and right pick what it plays for, Triangle describes it, and X assigns it. R2 and Triangle resets them.
- **Fishing:** X casts your line. When you hear the bite, Triangle reels it in. Square walks you to the nearest water and turns you to face it.

### Shops and services

- **Vendor:** up and down browse the items, and left and right switch between items for sale and buyback. X buys, or sells when you're on your own items. Square changes how many you buy, and Triangle gives details. R2 and X reads your money, R2 and Square repairs everything, R2 and Triangle reads your tracked currency, and R2 and Circle sells your grey junk.
- **Trainer:** up and down move, X learns, Square changes the filter between learnable, known and can't learn, and Triangle gives details. R2 and X reads your gold.
- **Flight master:** up and down choose where to fly, and X flies there.
- **Bank:** left and right switch between the bank and your bags. X moves an item between them, and Triangle gives details. R2 and X puts everything from your bags in the bank, and R2 and Triangle puts the bag you're on into a bank bag slot. To buy a bank bag slot, go to the last row of the bank and press X twice.
- **Guild bank:** left and right switch tabs and your bags. X moves an item, and Triangle gives details. R2 and X deposits gold, and R2 and Square withdraws it.
- **Mailbox:** X reads a mail. Inside it, left and right step through its attachments, Triangle gives details, and X takes one. R2 and Triangle takes everything, R2 and Square deletes the mail, and R2 and Circle returns it to the sender. R2 and X writes a new mail: pick the recipient from a list or type their name, type the subject and message, choose any attachments, then set any money to attach.
- **Auction house:** left and right switch between Browse, Sell and My auctions, and Triangle gives an item's details on every tab. On Browse, Square searches, X buys out, R2 and Triangle bids the minimum, and R2 and X makes your own bid. On Sell, X sells, and R2 and Triangle changes the duration. On My auctions, X cancels one.
- **Stable:** up and down choose your active pet, a stable slot, or buying a slot. X stables your pet, swaps it with a stabled one, or buys a slot after telling you the price. Triangle gives details.

### Social

- **Chat** (Start, Social, Chat): left and right switch channel, and up and down read the history. X writes a message: type it and press Enter. Square picks someone to whisper. Triangle reads the details of a link in a message, and R2 and Triangle moves to the next link. R2 and Square turns automatic reading on or off.
- **Whisper someone** (Start, Social, or Square in chat): left and right switch between friends, guild, people online and people nearby, up and down choose, and X picks.
- **Friends and guild** (Start, Social): left and right switch between Friends, Ignore, Who and Guild. X adds, searches or invites, Square edits a note, and Triangle removes someone or adds them as a friend. On the Guild tab, R2 and X promotes, R2 and Square demotes, and R2 and Triangle leaves the guild.
- **Party** (Back, in quest mode): up and down move through your group, and X targets someone. Left and right change the loot method if you lead, and Square reads it. Triangle makes someone the leader. R2 and X follows them, R2 and Circle trades with them, R2 and Square leaves the group, and R2 and Triangle removes them if you lead.
- **Target menu** (Start, in quest mode, with a player targeted): up and down choose, such as invite, trade or duel, and X does it.
- **Trade:** left and right switch between your side and theirs. X adds or removes an item, and Triangle gives details. R2 and X offers gold, and R2 and Triangle accepts the trade, or takes your acceptance back.
- **Dungeon Finder** (Start, Social): up and down move through joining or leaving, teleporting, your roles and the dungeons. X does the one you're on. Closing it doesn't take you out of the queue.
- **Battlegrounds** and **Arenas** (Start, Social): up and down choose, and X joins or leaves a queue. Triangle tells you about your queues, or the match you're in. In Arenas, right opens one of your teams.
- **Message log** (Start, Social): left and right switch between the Chat, Combat and FarSight tabs, and up and down read the messages, newest first.
- **Message settings** (Start, Social): up and down move through the kinds of message. X turns speaking that kind on or off, and Square turns showing it in the message log on or off.
- **Reset instances** (Start, Social): resets the dungeons you've been in, when you're alone or lead your group.

### Pop-ups

Invites, duels, trades, ready checks, resurrections, deaths and the like: **X** accepts, **Circle** declines, and **Triangle** reads it again. On a loot roll, X rolls need, Square rolls greed, and Circle passes. When you die, X releases your spirit, and Circle waits for someone to bring you back.

### Navigation and map

- **Minimap** (Back): up and down change the kind of thing, and left and right go nearer and farther. X targets it, Square walks you there, and Triangle refreshes.
- **Map** (Start, Map): up and down move through the list. X targets a place, then Square walks you there. Triangle zooms out to your continent, then the whole world, and Square travels to the zone you're on.
- **Minimap ping** (Start, Navigation): up and down pick a kind of thing, X turns its ping on or off, Square turns them all on, and Triangle turns them all off.

### Settings and the rest

- **Calendar** (Start, Calendar): left and right change the day, up and down the week, and L1 and R1 the month. X hears the day's events, and Triangle the month's holidays. R2 and X creates an event.
- **FarSight on and off** (Start, Controls, FarSight): X turns FarSight off and closes the menu, so you can play with keyboard and mouse. While it's off, the controller does nothing except Start, which opens the menu again so you can turn FarSight back on.
- **Party loadout** (Start, Controls): X switches the built-in party loadout on or off.
- **Main menu controls** (Start, Controls): only for when the controller is stuck acting as if you're still on the login screen after you've entered the world. X switches it back to in-game controls.
- **Control scheme** (Start, Controls): choose, make and edit control schemes, button by button. The screen explains itself when it opens.
- **Speech settings** (Start, Audio): up and down change the speed, and left and right change the voice. Triangle switches speech between automatic, FarSight's own voice and your screen reader. R2 and Square chooses whether FarSight's voice cuts off your screen reader.
- **Sound volume** (Start, Audio): the top row sets all of FarSight's sound effects at once, and each row below it is one kind of sound. Up and down choose a row, and left and right change its volume, playing a sample each time. X reads the row again, and Circle closes.
- **Character creator** (Start, Game, or at character select): up and down move between the options, left and right change them, X accepts, and Triangle reads a summary.
- **Delete a character** (Start, Game): up and down choose, and X deletes, asking twice.
- **Tutorial** (Start, Game): X for the next tip, Square for the previous one, and Triangle to repeat it.

---

## 11. Getting help and reporting problems

- **Query mode,** Start and Back together, tells you what any button does.
- **The tutorial** is in Start, then Game, then Tutorial.
- **To report a problem with a quest,** press Start, then Feedback, then Report quest. **For anything else,** use Comment in the same place.
- **If something isn't working,** post in bug-reports on our Discord, https://discord.gg/7f5Tyc38wM, and upload the FarSight logs with your post: kilrogg.log and ysera.log, both in your FarSight folder. Questions about how to do something go in help.

---

## 12. First things to try

1. Make your character: at character select, press Triangle. Step 5 in section 1 has the details.
2. Turn on query mode with Start and Back together, and press buttons in each mode to hear what they do. Start and Back again turns it off.
3. Hold both triggers, and use D-pad up and down to hear your objectives list. Press Square to walk to one, and hold D-pad up to follow the route.
4. Sweep the right stick to hear what's around you, R3 to lock on, and X to interact.
5. Hold R2 and try your class bar, and hold L2 for your action bar.
6. Try your first fight, from the top of section 6.
7. Open the Start menu and look through the quest log, your inventory and the map.
