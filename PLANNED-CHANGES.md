# Planned changes

Bugs, ideas and story ideas from a two-player play test (Dec 5, 2026). These are planned for later. Nothing here is built yet unless it says **Fixed**.

Each item keeps the tester's own words in quotes, then a short note on what it means and where to start in the code (`index.html` is the whole game). Pick one, make a branch, open a pull request.

Status key: **Fixed** (done, version noted) · **Planned** · **Needs a decision** (talk it over before building)

---

## Bugs

### B1. Screen acts oddly until a full reload
> "sometimes the screen will act oddly and I have to reload the entire screen"

**Planned.** Needs steps to reproduce first: which device, what was on screen, what "oddly" looked like (stuck camera, blank map, frozen input, wrong size). Good first suspects: the resize handler and camera (`ZMIN`/`ZMAX`, `cam`), the layout module (`layFloats`), and coming back to the tab after it was in the background.

### B2. Train vanishes in co-op if you don't have a train
> "Train when you co-op just disappears if you don't have a train."

**Planned.** When one player has the train and the other hasn't built it, the train should still show on the shared map (drawn from the owner's state) instead of disappearing on the other screen. Look at how the train is drawn and synced in the co-op code.

### B3. One player couldn't reach the other's land
> "Couldn't access your land, tho you could access mine lol 😂"

**Planned.** Probably the private map rule (a partner's land opens only after you find their farm and interact), applied on one side only. Check that the "found friend's farm" flag is set and saved for both players.

### B4. Fallen trees
> "Fallen trees - we should clear those ourselves??"

**Needs a decision.** "Clear trees" already exists in Farm builds (1 grain a tree). Decide whether fallen trees on the map should also be clearable by the player by hand, and what that gives (wood, grain, room to build).

### B5. Zoom in further
> "Can you zoom in any more??"

**Fixed in 9.7.** The closest zoom is now about 1.5 times closer than before (`ZMAX` range raised from 3.5–8 to 5–10).

### B6. Shirt colors and the scarecrow
> "Co-op shirt colors? Could you choose your shirt color? Maybe the clothier? Also, can you make the scarecrow a light purple shirt? He looks a bit like a person in the corner of your eye haha"

- Scarecrow shirt: **Fixed in 9.7.** Now light purple.
- Choose your shirt color: **Planned.** Let each player pick a shirt color, either in Settings or by visiting the clothier (a building that already exists). Send it in co-op so the friend sees it.

### B7. Water is hard to get around
> "Water - bridges? Hard to go around all the time"

**Planned.** Bridges are only placed automatically now, and "Filled-in water" can remove water. Add a buildable small bridge (a decor item, 1 to 2 tiles) the player can place across rivers and ponds.

### B8. Mixer says "all 4" but there are 5 dials
> "it acts like there 4 sliders on the mixer, but there's magic too? So there's actually 5 🤷♀ like it'll say "all 4" and stuff haha 🤣 🤷♀"

**Fixed in 9.8.** Magic is no longer a slider. The radio has four sliders again, and Magic is a button that shows up in Chapter 4: tap it for 30 seconds of shimmer, then it rests for a minute. While it glows, animals sometimes do tricks. (In 9.7 the hints briefly said "every dial but Magic"; 9.8 puts them back to "all four".)

---

## Ideas

### I1. Train entry points and stops
> "Train - entry points at the halfline, and you can add stops and stuff?"

**Planned.** Let the train enter the map at the midline and let players build extra stations along the track.

### I2. Discover the train
> "Train - you can discover it?"

**Planned.** Make the train something you find (like other landmarks) instead of something that is just there.

### I3. Sheriff and jail
> "Sheriff to help with bandits? Jail?"

**Planned.** A sheriff villager who helps in raids, and a jail building where caught bandits go.

### I4. Bandits that peek out and can be won over
> "Animation for bandits? Haha 🤣 they can peek out of the fog the first time they appear! Ooh maybe you can have where you offer them grain and win some of them over? Like if some are orange instead of red, you can offer grain or something and they can become townspeople or guards or whatever?"

**Planned.** Two parts:
- A short animation the first time bandits appear: they peek out of the fog.
- Some raiders show orange instead of red. Offering them grain wins them over, and they join the town as townspeople or guards. Raider logic is in `raiderTick` and `startRaid`.

### I5. Townspeople have babies
> "Do the townspeople have babies and populate the world?"

**Needs a decision.** Town growth through families instead of only new arrivals.

### I6. The hermit gets a job
> "Can the hermit guy become like a town secretary or something? Like he just stands there usually; maybe he can help with town going-ons? Or leadership? 🤷♀ or he can visit your house?"

**Planned.** Give the hermit a role (town secretary or leader) and let him visit the farmhouse now and then.

### I7. More story ideas coming
> "I'll put plot line ideas in the next text - I've got a ton haha. Might make it into a Google doc?"

See **Story ideas** below.

### I8. The Queen and a castle
> "The queen is on the telegram - maybe we can use that haha 🤣 make a whole castle you visit? Since she seems nice? Or have a king somewhere try to start a war?"

**Needs a decision.** The Queen already shows up in telegram messages. Options: a castle you can visit, or a rival king who threatens war.

### I9. Water wheel for power
> "Water wheel for electricity?"

**Planned.** A water wheel build on a river tile that powers lamps or industry.

### I10. Cozy mode and keeping trees
> "If this is going to be a cozy game (oh, you could have settings for cozy without much conflict or regular with conflict??) then we probably want some trees and things to stay around?? Or at least we need to build more orchards…. 🤔"

**Needs a decision.** Two parts:
- A game mode setting: Cozy (few or no raids) or Regular (with conflict).
- Keep more trees around as the farm grows, or add orchards you can plant.

### I11. Move the train line southwest
> "Train could move a smidgen to the southwest - like 10 or 15 blocks and that way it doesn't block/cut through the fields as much?"

**Planned.** Shift the rail line 10 to 15 tiles southwest so it doesn't cut through fields. Check saves that already have track.

### I12. Suggested town layout
> "Sandbox is great, but maybe have a couple suggestions for where the town center could be? Like when I first played the game, I did all of the optional ones right away and then I had like the coal mine next to a field, and stuff like that - you'd probably group things more by townspeople/houses, fields and things, and industrial? Idk how exactly to do this, but I'm sure we can figure out something."

**Needs a decision.** Show soft zones when placing builds (town center, fields, industry), or suggest a spot for each build based on its type. Keep free placement.

### I13. More kinds of land
> "Different rivers? What about ponds and lakes? I loved the volcano 🤣 maybe there can be mining near there? Or something? Beaches, deserts, etc?"

**Planned.** More map variety: different river shapes, ponds and lakes, mining near the volcano, beaches and deserts.

### I14. More players in co-op
> "How many co-ops can join together? Maybe instead of having them back right up into each other, there can be a central meeting point (like spokes of a wheel 🛞) and that way you can have more than 4? Or something like that 🤷♀"

**Needs a decision.** Co-op is 2 players today. A hub-and-spoke map (farms around a shared center) could allow more. This needs the online database question settled first.

---

## Story ideas

> "1. Neighboring cities/castles, queens and kings, etc. (mini map? Once you get to the industrial age/telegrams maybe?)"

**S1. Needs a decision.** Nearby cities and castles, maybe with a mini map once telegrams arrive.

> "2. Raiders that you could win over? Humanizing them lol."

**S2.** Same as idea I4.

> "3. Does your person become the queen/king of your land? Or the ruler or something? Is that too much power? Haha"

**S3. Needs a decision.** Whether the player becomes the ruler of their land.

> "4. Ooh for cozy games - rescuing animals?"

**S4. Planned.** Animal rescues. This would fit with the farm dogs and the new animal pens.

> "5. Do you fall in love and have kiddos?"

**S5. Needs a decision.** Romance and family for the traveler.

> "6. Deaths - you attend funerals? (No kids die - they run into homes as soon as raiders appear?) lol 😂 Sheriff comes along when more townspeople come?"

**S6. Needs a decision.** Funerals for townspeople. Children always hide indoors during raids. A sheriff arrives once the town is bigger (see I3).

> "7. Other city ceremonies that you can attend?"

**S7. Planned.** More town events like the barn raising and chapel service.

> "8. Ooooh can you have an animation of watching a sunset? If you put a bench by your house or something? (You can't sit on benches right now)"

**S8. Planned.** Benches you can sit on, with a sunset-watching moment near the farmhouse.

> "9. Orphanage, actual church(?) (currently just the turnip church which is hilarious), theater, more houses, campgrounds, the ocean, etc. - just random ideas to add more depth"

**S9. Planned.** New builds and places: orphanage, a real church, theater, more houses, campgrounds, the ocean.

> "10. Let's sit down and brainstorm some plot lines??? Ooh 😮 like where do we want to go with this? Will there eventually be cars and things? Will you turn the original little farmhouse into the castle, or can we build one somewhere else to keep the cozy vibes? What vibes are we going for?"

**S10. Needs a decision.** The big direction: how far the eras go (cars?), whether the farmhouse becomes a castle or a castle goes somewhere else, and the overall feel. The farmhouse now upgrades up to Estate (9.6), so a castle can be its own build.

---

See also [ROADMAP.md](ROADMAP.md) for the magical creatures plan and other queued work.
