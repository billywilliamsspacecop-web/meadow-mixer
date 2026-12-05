# Meadow Mixer roadmap

Planned, not built yet. Pick one up, branch, and open a pull request.

Bugs, ideas and story ideas from play testing are in [PLANNED-CHANGES.md](PLANNED-CHANGES.md).

## Magical creature encounters (queued)

Rare, friendly-or-odd visitors that show up as the farm grows. None of these exist in the game yet.

### Elves: magic camp
- Small chance each in-game day, from about Chapter 3, that elves set up camp in a clear spot near the farm edge.
- The camp is a few tents, a glowing fire and floating lights at night. It stays for a few days, then packs up.
- Visiting the camp: talk to them, trade grain for a small charm (for example faster crop growth for a day, or a calmer raid night).
- Ideas: elves leave a ring of mushrooms where the camp was; music on the Mixer gets a faint chime layer while they are near.
- Code notes: reuse the traveler/villager walker for the elves, a deco-style object for the camp, save it in state with a timer so it survives reloads.

### Dwarves: mountainside
- Found at the map edge, where a mountainside or cliff face would be (needs a rocky edge strip added to the map first).
- A dwarf mine entrance that is discovered like other landmarks. Dwarves trade stone and tools, maybe help with stone walls or the farmhouse Estate.
- Ideas: hammering sounds when near, lantern light at night, a dwarf that walks to the farm once to trade.

### Passers-through
- Reindeer herd (winter feel, snow later), crossing the map along a path and leaving.
- Other one-off visitors: a wandering wizard, a giant tortoise, fireflies swarm, a unicorn sighting that is very rare.
- They walk through, can be watched or tapped for a Journal note, and do not stay.

### Shared rules for all creatures
- Rare and not every playthrough, so each one feels like a find.
- Journal records the first sighting of each kind.
- In co-op, both players should see the same visitor (sync the spawn the same way raids are synced).
- Never block paths or fields; they pick open tiles.

## Also queued
- Map look: fog shroud over unexplored land, grey map edges, landmarks.
- Co-op world: train loop through the villages, bandit factions, random farm layouts.
- Neighbors: trader, blacksmith, townsfolk, bards and shopkeeps.
- Always-open co-op world needs an online database (choice still open).
