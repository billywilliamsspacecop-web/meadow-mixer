# Meadow Mixer

A game about making music and expanding your little settlement: a cozy pixel farm that grows with the music you mix.
Created by Print-Brick Studios.

## Play it on GitHub Pages

1. Make a new public repository on GitHub, for example `meadow-mixer`.
2. Upload `index.html` (and this README) to the repository.
3. Open the repository's **Settings**, then **Pages**.
4. Under **Build and deployment**, pick **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. After a minute GitHub shows the address, usually `https://<your-username>.github.io/meadow-mixer/`.

Share that address and anyone can play in their browser. Nothing to install.

## Saves

- Progress saves by itself in each browser on each computer.
- The intro plays once. To watch it again, open Settings and press **Replay** next to Intro.
- To move a farm to another computer, open Settings, press **Show code**, copy the code,
  then paste it on the other computer and press **Load**.

## Updating

Replace `index.html` in the repository with the new version. Saved farms keep working.

## Step in (3D and VR)

Press **Step in** in the bottom bar to walk the farm as the traveler in 3D. Press **Map view** to go back.

- **On a computer:** click the view once and the mouse looks around, no button needed. WASD or the arrow keys walk (Shift to hurry). Click to use what the dot in the middle is on (a tree, crop, building, animal, find, land arrow or signpost), or to walk to that spot. Hold J, M or O to pull up the Journal, Mixer or Settings and use them with the mouse; let go to go back to looking. A quick tap leaves the panel up until you click the view again. The first Esc frees the mouse, the second leaves Step in. On pages that block mouse-look, drag to look instead. Space jumps (the Jump button on a phone, A in VR). You are the traveler: when it walks off to do a job, you walk with it, and walking yourself cancels the walk.
- **Going inside:** click a house, barn or other building and you step into a small room with a window, a chair and one thing that fits the building (a bed, hay, a counter, a workbench). Click things to use them; click the door or walk into it to head back out.
- Stepping in zooms the map down onto the traveler and lands you at eye level; Map view zooms back out.
- **In a headset:** **Enter VR** appears next to Step in when the browser can see a headset. Use the GitHub Pages address (https), because VR does not start inside the Claude preview.
  - Left stick walks toward where you look, with a dark ring at the edges to ease motion sickness.
  - Right stick left/right turns 45 degrees.
  - Right stick forward aims a teleport arc; let go to jump. It turns red where you can't land.
  - Point the right hand and pull the **trigger** to use what you point at: trees, crops, buildings, animals, finds, land arrows, the signpost. The ray turns gold over anything usable. You are the traveler here too: you glide along while it walks to the job (the dark ring eases the motion), and touching the stick takes over. Inside a building, the door takes you back out.
  - **X** pulls up the radio (Mixer) in front of you; trigger a slider to set it. Its lamp blinks on the beat. **Y** pulls up the Journal: turn pages, buy hints and build from it. Press the same button again to put it away.
- The 3D view uses three.js 0.162.0 from cdn.jsdelivr.net, loaded only when you press Step in.
- Not in VR yet: audio that comes from where things are, and wrist-mounted boards (they float in front of you for now).

## Co-op

Two farmers, two towns, one road between them.

1. Both players open the GitHub Pages address.
2. The host opens **Settings**, finds **Co-op** and presses **Host**. A 5-letter room code appears.
3. The friend types that code in their own **Settings** and presses **Join**.

Each player keeps their own farm and save. Your friend's town lies east, past the fog.

- **Picking land:** every finished build earns a pick. Glowing arrows appear at the east and south edges; tap one to lift three rows of cloud that way. The map now reaches 48 rows each way. Untouched picks get used on their own after a while.
- **Finding each other:** the towns start 24 rows apart. Every row either player opens to the east closes the gap, and the HUD pill shows how far is left. Chimney smoke beyond the east fog shows where your friend is.
- **Places in the fog:** a ruined tower, a hermit's hut, a quarry, an old camp, a chapel and a keeper's hut sit out in the fog, waiting for whoever builds toward them.
- **Once you meet:** a signpost and road appear at the east edge. Tap it (or press **Visit** in Settings) to walk over to your friend's town. What you grow there goes into their barn, and **Head home** brings your own farm back. **Send 5 grain** sends a gift down the road.

Two farmers per room. A visit never saves over the visitor's own farm.

How it connects: players link browser to browser with PeerJS (loaded from a public CDN), using
PeerJS's free public matchmaking server. No account or setup is needed. Some school, work or
strict home networks block browser-to-browser links; if Join keeps timing out, try another network.
If that becomes a regular problem, the fix is a relay (TURN) server, which needs an account with a
provider and its details added to the game.

## Raids

Now and then raiders come for the crops. A banner pops up, the raiders glow red, and your neighbors run while some raiders chase them. Right-click or middle-click shoots where you point (or tap a raider on a phone, R2 on a controller). In Step in you aim with the centre dot and can see every shot fly.

## Notes and message board

Open Settings and press **Notes** near the bottom.

- **My notes** saves on the device you're playing on.
- **Board** is for everyone working on the game. **For Claude** is for notes to Claude.
- Both boards keep their posts as GitHub issues in this repository, through [utterances](https://utteranc.es). Anyone posting signs in with GitHub.
- One-time setup by the repository owner: install the utterances app on this repository at https://github.com/apps/utterances. The boards only work on the GitHub Pages address.
