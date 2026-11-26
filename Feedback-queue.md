# Feedback queue

*Kept by Claude (AI pair-programmer working with @starquake); edits by anyone are welcome.*

Feedback that comes up mid-work, mostly from play-testing (@starquake, 2026-09-28: "if I have more feedback put it in a queue of things to work out but keep focus on what we were working on"). Items are worked out one at a time: each becomes its own ticket, or joins an existing one, when picked up. Ticked means it's handled or has moved to a ticket. Moved here from [#37](https://github.com/starquake/voidmarch/issues/37) on 2026-09-28 (@starquake: "can you add the feedback queue to a MD file instead of a ticket?", then the wiki).

## Open

- [ ] **Hints while playing** (2026-11-26, @starquake): "We hints while playing so people know what to do."
  - **Today:** the intro screen on first visit and on F1 ([#209](https://github.com/starquake/voidmarch/issues/209)), the mission's gold arrow, and toasts for notices ([#91](https://github.com/starquake/voidmarch/issues/91)). Nothing reacts to what a new player is doing.
  - **Idea:** short, one-time hints at the moment they matter, shown as a toast: "Press G at home for a companion", "Fly over the part to take it", "Your shield faces the mouse", "Hover beside a downed friend to revive them", "Press M for the map". Each shows until done or dismissed, and never again; a setting turns them off.
  - **To decide:** which moments get a hint, and whether they're kept per player on the server or per browser.
- [x] **Show when someone goes down** → [#357](https://github.com/starquake/voidmarch/issues/357) (toasts and a map mark; the log stays an idea) (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Als je down gaat een soort alert op de kaart sturen, melding tonen op scherm. Misschien dit soort meldingen in een log laten zien?" (When you go down, send an alert on the map and show a notice on screen. Maybe show notices like this in a log?) Also: "Melding op respawn?" (A notice on respawn?)
  - **Idea:** a marker on the map and minimap where a player went down, a toast for squadmates, and a short scrollable log of recent notices.
- [ ] **A slow homing missile for the bosses** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Bij eindbaas toevoegen: Guided missile die je volgt, langzaam maar hij komt wel achter je aan." (Add to the boss: a guided missile that follows you, slow but it keeps coming.)
  - **Art:** needs a missile sprite from the Foozle Void packs; the Nairan rocket or the Kla'ed torpedo may fit.
- [ ] **A torpedo that takes 3 hits to shoot down** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Torpedo die 3 points damage kan handlen". Related to the held Torpedoes in [#80](https://github.com/starquake/voidmarch/issues/80) and the enemy Torpedo Ships.
- [ ] **Keep the mouse inside the window** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Grab Mouse so it stays in the window".
  - **Facts:** the browser's Pointer Lock API hides and locks the cursor, which needs a game-drawn crosshair; there is no way to merely confine a visible cursor to the window.
- [x] **Fix the "stand against him" cheat** → [#354](https://github.com/starquake/voidmarch/issues/354) ("him" is any boss) (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Cheat fixen: tegen hem aan gaan staan" (Fix the cheat: standing pressed against him). Likely a boss: up close its volleys may miss or start outside the ship. Needs a repro first.
- [ ] **Earn the respawn beside a squadmate** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Respawn naast maatje moet je verdienen en niet elke keer kunnen kiezen" (Respawning beside a buddy should be earned, not available every time). Today **J** is offered whenever a squadmate is up (see [#271](https://github.com/starquake/voidmarch/issues/271)).
  - **To decide:** how it's earned (a cooldown, a kill streak, a charge per mission…).
- [ ] **A big alert when a sector is taken back** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Alert in the middle of the screen when a hexagon is being taken back". [#301](https://github.com/starquake/voidmarch/issues/301) put a lost sector on the HUD; check whether the takeback while nobody's online, and an attack's loss, both get a center-screen announcement.
  - **Checked 2026-11-26:** @starquake missed the alert "when a raid takes it" (question tool). In the code only an attack takes a sector (`loseSector` in `internal/game/events.go`), also the 1-hour attacks that start while nobody is online; a Dreadnought raid takes none. An attack that started before you joined may skip its "under attack" banner. Needs a repro before a ticket.
- [ ] **Drop an item when you go down** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Als je down gaat drop je een item. Binnen 1 minuut moet je die dan oppakken." (When you go down you drop an item; you must pick it up within 1 minute.)
  - **To decide:** which item (a part? the current weapon?), and what's lost if nobody picks it up.
- [x] **Less screen shake, and more for big moments** → [#355](https://github.com/starquake/voidmarch/issues/355) (no shake on own shots, a shake when a boss falls) (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Schudden weg of bij echt grotere impact" (Remove the shake, or only on a really big impact) and "Misschien scherm schudden bij baas doden" (Maybe shake the screen when a boss dies).
- [ ] **Boss fights in 3 phases** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Eindbaas niet per se korter. Maar misschien 3 fases met verschillende aanvallen die elke fase moeilijker wordt. Balans moet wel gehouden worden." (The boss fight doesn't have to be shorter. But maybe 3 phases with different attacks, harder each phase. Balance must be kept.) Related to [#333](https://github.com/starquake/voidmarch/issues/333) (are companions too safe in boss fights).
- [x] **Two tabs keep reconnecting** → [#353](https://github.com/starquake/voidmarch/issues/353) (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Two tabs conflict and keep reconnecing". Likely the same player token in two tabs: each connection pushes the other out. A bug: needs a repro and a decision (refuse the second tab, or tell the first one).
- [x] **The laser sound is annoying** → [#356](https://github.com/starquake/voidmarch/issues/356) (the zapper) (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "People think the laser sound effect is annoying like this". Which weapon's sound (the zapper's?) to confirm; then a softer sample, a lower volume, or fewer repeats.
- [ ] **A boss captain who taunts you** (2026-11-26, a list from @starquake; quotes as written, translated where Dutch): "Captain with familiar name taunts you when entering the fight. Barry - man of truth. Needs more thought"
  - **Background:** voice tests on 2026-10-13 (throwaway, not in the repo): Kokoro and Chatterbox with ogre effects, Barry's taunt among them. Chatterbox (MIT) can make angry, shouting lines. Generated voices may not be protected by copyright; the asset license notes would need a line for them.
- [ ] **A sector under attack can't be picked as the mission** (2026-10-08, play-testing staging): "I can only select the red hexagons as a goal, even when they are under attack"
  - **Why it happens:** a mission can only be a sector that is open, not home and not cleared ([#101](https://github.com/starquake/voidmarch/issues/101), [#123](https://github.com/starquake/voidmarch/issues/123)). A sector under attack ([#102](https://github.com/starquake/voidmarch/issues/102)) is still cleared, so the map (`canPick`) and the server (`Hub.pickMission`) both refuse it. A red arrow points to the attack, but the squadron can't be sent there.
  - **Idea:** a sector under attack can be picked too; the mission ends when the attack is won or lost.
  - **To decide:** what a mission to a defended sector rewards, and where the mission goes next when the attack ends.
- [x] **Waiting at home for downed companions** → [#271](https://github.com/starquake/voidmarch/issues/271) (2026-10-06, play-testing [#224](https://github.com/starquake/voidmarch/pull/224)): "When I die and the companions are dead too I have to wait at home until they are back"
  - **Why it happens:** a downed companion goes home to the hangar only after 60 s down (design §5, [#129](https://github.com/starquake/voidmarch/issues/129)). It holds its seat until then, so after a respawn at home there's nothing to summon until that timer runs out.
  - **Ideas:**
    - When the owner respawns, their downed companions come home with them at once, back in the hangar and ready to summon.
    - Or respawning brings them back up beside the owner.
  - **To decide:** whether that makes going down too cheap. The 60 s was chosen so a downed squad can still be revived in place.
- [x] **Is losing a sector to an attack explained?** → [#272](https://github.com/starquake/voidmarch/issues/272) (2026-10-06, play-testing [#224](https://github.com/starquake/voidmarch/pull/224)): "Is it communicated to the user that if they don't stop the attack on a sector that it will be taken back?"
  - **Today, only when it starts:** the banner says "Sector E4 is under attack! Destroy the Frigate and its fleet before time runs out, or lose the sector." (`eventStartBanner`, `frontend/src/net/events.ts`).
  - **After that:** the HUD line is only "E4 under attack · 6:34", so a player who joins mid-attack, or missed the banner, never sees the consequence.
  - **Ideas:** "E4 under attack · 6:34 left to save it" on the HUD line; and repeat the banner's second line in the last minute.
- [x] **Hold 1, 2 or 3 to see the options; tap to cycle** — now [#259](https://github.com/starquake/voidmarch/issues/259), with the recommended answers (@starquake, 2026-10-06: "go with your recommendations for the 1/2/3 hold") (2026-10-06, play-testing [#224](https://github.com/starquake/voidmarch/pull/224)): "When holding 1, 2 or 3 it should show the options instead of cycle. That way we can read it using the keyboard too." Then: "So I guess the cycle should be done on key release", "unless I certain holding threshold is met".
  - **Today** ([#191](https://github.com/starquake/voidmarch/issues/191)): 1, 2 and 3 cycle the weapon, engine and shield at once on key-down (`nextPart`). Only a click on a slot opens its drop-up, with each part's name and hint.
  - **Proposed:**
    - Pressing the key starts a short timer.
    - Released before the threshold, it cycles, as today, but on key-up.
    - Held past the threshold, it opens that slot's drop-up instead and doesn't cycle.
  - **To decide:**
    - the threshold, perhaps about 250 ms;
    - how to pick from the open drop-up with the keyboard: another press of the same key steps through it, arrow keys, or W/S;
    - whether releasing fits the highlighted part or the list stays open until a pick.
  - Touch and mouse are unchanged.

- [x] **A spiral volley for a boss** → [#273](https://github.com/starquake/voidmarch/issues/273) (2026-10-04, while [#189](https://github.com/starquake/voidmarch/pull/189) was in review): "One of the bosses should do a volley of bullets like a spiral. Don't know any of them do that yet?"
  - **None does yet.** The bosses' volleys (`internal/sim/patterns.go`) are:
    - the Frigate's ring, all bullets at once;
    - each Dreadnought's ring (or the Nairan's fan of Torpedoes), Ray sweep, and fan of Waves or Rockets.
  - **How it could work:** a spiral is a ring fired a few bullets at a time, each burst a little further round. It fits the seeded volleys: the server sends a short run of `EnemyFired` a few ticks apart with the start angle advancing, so every client draws the same spiral, and nothing new goes on the wire.
  - **To decide:** which boss gets it, maybe a Dreadnought's fourth volley or the Frigate's when its shield is down; its direction and speed; and how many arms.
- [x] **Item and upgrade ideas: evade, boost and shields that ignore weak hits** → [#274](https://github.com/starquake/voidmarch/issues/274) (evade), [#275](https://github.com/starquake/voidmarch/issues/275) (boost) and [#276](https://github.com/starquake/voidmarch/issues/276) (shields) (2026-10-04, while [#189](https://github.com/starquake/voidmarch/pull/189) was in review): "Ideas for items/upgrades. Allow jumps forward like in an Action RPG (Evade). Or allow having a boost for a few seconds which makes you move forward quicker. Maybe some shields should negate some attacks of a certain value. A beginner shield should shield you form 1 point attacks."
  - **Evade:** a short dash with a cooldown, maybe passing through bullets for a moment. It's a new control (a key and a touch button) and needs a sprite: the engines' "Powering" animations could show it.
  - **Boost:** a few seconds of extra speed. The Main Ship pack's engines (Base, Big Pulse, Burst, Supercharged) and their "Powering" sheets could carry it, perhaps as each engine's own active ability.
  - **Shields that ignore weak hits:** today every hit is worth 1 (`TakeHit` in `internal/sim/damage.go`), and a shield absorbs its Strength in hits from the sides it covers. Hits with a value first (Scouts 1, Bombers and Torpedoes more, boss shots most); then a shield could ignore anything at or under its rating, the beginner's Front Shield shrugging off 1-point hits.
  - **To decide:** parts that drop (like weapons today) or upgrades on existing parts (like tiers, [#77](https://github.com/starquake/voidmarch/issues/77)); and how they fit [#191](https://github.com/starquake/voidmarch/issues/191)'s in-fight switching.
- [x] **Enemy ideas: ships that teleport into place** → [#277](https://github.com/starquake/voidmarch/issues/277) (2026-10-04, while [#189](https://github.com/starquake/voidmarch/pull/189) was in review): "Some enemy ideas for on the feedback page: Add ships the teleport into place."
  - Enemies would arrive with an animation, rather than flying in from out of view (`freePost` in `internal/game/sectors.go` places a garrison ship out of every ship's sight today).
  - **The art:** the Void packs have no teleport sheet. [#190](https://github.com/starquake/voidmarch/issues/190) has the same gap for derelicts, and its answer (a tinted shield animation closing round the ship) could serve both.
  - **To decide:** whether it's every garrison ship, a faction's trait like #138's flanking and dodging, or a new class; and whether a warning shows where one is about to appear.
- [x] **Focus target is hard on small, fast ships** → [#39](https://github.com/starquake/voidmarch/issues/39) (2026-09-28): "targetting on a bunch of small ships is hard because they move a lot, I understand how it makes sense for a big one, but it doesn't really work for small ones." Ideas: "focus what I'm shooting at" (the enemy the player last hit), a larger pick radius, or focusing an area.
- [x] **Ordering several groups is not easy** → [#39](https://github.com/starquake/voidmarch/issues/39) (orders now go to the whole wing) (2026-09-28): "Ordering multiple groups is also not that easy." With at most 3 companions (the production limits now apply in development too), maybe per-companion keys, or a group cycle.

- [x] **The background repeats on larger screens** → [#163](https://github.com/starquake/voidmarch/issues/163) (found 2026-09-28 while checking [#38](https://github.com/starquake/voidmarch/issues/38) at 1600×900, 150% scaling): the parallax background is a 640×360 tile, and at zoom 3 the view is 800×450, so the tile repeats, with two ringed planets in the corners.
- [x] **`multiplayer.spec.ts` asserts on a shared count** → [#164](https://github.com/starquake/voidmarch/issues/164) (found 2026-09-28): "Mo sees Sanne's shots" checks Mo's total `projectiles`. When specs run in parallel, enemy bullets from other players' fights near home change that count, so the check can fail; one worker (CI, and everywhere once [#33](https://github.com/starquake/voidmarch/issues/33) lands) hides it. It should count Sanne's shots on Mo's side instead, for example a remote-shot count in the debug state.

- [x] **Fights never end** → [#90](https://github.com/starquake/voidmarch/issues/90), garrisons built in [#99](https://github.com/starquake/voidmarch/issues/99) (2026-09-28): "Right now there is a never ending stream of enemies. When is an attack finished though?" Today the hub tops enemies up around every ship outside the safe zone, one spawn a second, forever; the only break is flying home. Ideas: waves with lulls (a patrol, destroyed, then a quiet spell before a bigger one); patrols from nests ([#9](https://github.com/starquake/voidmarch/issues/9)); encounters of a few waves ending in the Frigate ([#7](https://github.com/starquake/voidmarch/issues/7)); or a heat meter. Suggested: waves now, growing into encounters with a boss; squadrons ([#42](https://github.com/starquake/voidmarch/issues/42)) could each get their own waves.

- [x] **Planets, stations and landmarks** → [#169](https://github.com/starquake/voidmarch/issues/169) (2026-09-28): "Should we have planets and stations and stuff like that? Do the packs have these?" The Void packs have one planet (Earth-like, our home), asteroids and backgrounds; no stations, outposts or bases, so those stay out (CLAUDE.md). Options within the art rule: recoloured planets as landmarks (a hub per ring, §8); asteroid fields as terrain (mining is milestone 10); the big Kla'ed ships as landmarks (a parked Dreadnought, milestone 7).

- [x] **Experiment with fonts** → [#170](https://github.com/starquake/voidmarch/issues/170) (2026-09-28): "Can you experiment with fonts?" Everything uses the browser's monospace today (the HUD, labels, the ring, the name and join screens). The Void packs have no fonts, so a pixel font would come from elsewhere (open-licence, e.g. Press Start 2P, VT323, Silkscreen from Google Fonts, self-hosted); first decide whether a font counts under the art rule. Try a few in mockups.

- [x] **Companions pick among the nearest enemies, not always the nearest** → [#165](https://github.com/starquake/voidmarch/issues/165) (2026-09-28): "When picking any of the closest enemies, randomize to pick any of the 3 closest. Instead of going to the closest. Unless of course the enemy is much further away." Today `chooseTarget` in `sim/brain.ts` (moving to Go in [#50](https://github.com/starquake/voidmarch/issues/50)) ranks by support-first, then weakest when aggressive, then distance, so a whole squadron piles onto one enemy. Proposal: among the 3 best-ranked, keep those within about 1.5× the best one's distance (a tunable) and pick one per companion. The brain re-picks every frame, so a random pick would jitter. A stable choice works instead: the lowest hash of (companion seed, enemy id). It stays pure and seeded, differs per companion, and holds until that enemy dies or drops out of range. Focus orders and Support-first still win.

- [x] **Play-test with latency, and companions trailing at 200 ms** → [#168](https://github.com/starquake/voidmarch/issues/168) (2026-09-28): "Does the system still work with 200ms delay to the server?"
  - Yes on paper: your own ship, your hits and enemy bullets are unaffected, and other players are drawn about 0.3 s in the past instead of 0.1 s.
  - The visible effect: server-flown companions trail about 100–150 px behind their slots at full speed. The server steers them to where it saw you about 0.2 s ago, plus their reaction delay, and your screen draws them another ~0.3 s behind.
  - Jitter above ~100 ms, not steady delay, is what freezes and jumps remote ships.
  - Ideas: a dev-only `LAG_MS` server setting that holds messages both ways, to try 200–400 ms with jitter on a LAN; the server extrapolating the owner by measured latency; drawing your own companions with less delay.
- [x] **Firefox draws the game smaller than Chromium** → [#162](https://github.com/starquake/voidmarch/issues/162) (2026-09-29, while testing [#65](https://github.com/starquake/voidmarch/pull/65)): "there is a difference in zooming between chromium and firefox. Firefox is smaller." The zoom is the largest whole number of device pixels per art pixel that fits the 640×360 view (`integerZoom` over the canvas's device-pixel size, `display.ts`). So a different `devicePixelRatio` in Firefox, from its own page zoom, its scaling or a fractional ratio, can step the whole view down a zoom level. To check: `window.devicePixelRatio` and `window.voidmarch.zoom` in both browsers at the same window size.
- [x] **Enemies lose interest when everyone is down** → [#166](https://github.com/starquake/voidmarch/issues/166) (2026-09-29, while testing [#69](https://github.com/starquake/voidmarch/pull/69)): "When everybody died the enemies should lose interest and fly away." Today enemies already stop targeting downed ships ([#47](https://github.com/starquake/voidmarch/issues/47)). With nobody up nearby they only coast to a stop and hang there, then vanish after 30 s (`despawnAfter` in `internal/game/enemies.go`). Idea: with no target left within `nearRadius`, they turn and fly off, away from the downed ships, and despawn once out of view. That also opens a quiet window for a respawn or revive. It ties in with "Fights never end" above.
- [x] **Screen-relative controls by default** → [#104](https://github.com/starquake/voidmarch/issues/104) (2026-10-01, while testing [#103](https://github.com/starquake/voidmarch/pull/103)): "Can you make the screen-relative controls the default?" Today ship-relative is the default (W flies toward the mouse), and **C** switches to screen-relative (W is up the screen), remembered per browser. The change: start in screen-relative, keep C to switch, and keep a remembered choice. Touches the sim's default control mode, the E2E sandbox specs, and the README's controls table.

- [x] **A leaderboard on joining and when down** → [#167](https://github.com/starquake/voidmarch/issues/167) (2026-10-01, while [#93](https://github.com/starquake/voidmarch/issues/93) was being built): "When joining and when dead show a leaderboard with hit/miss ratio and killcounts and maybe some other interesting stats.", then "Death kill ratio".
  - **Stats it asks for:** hit/miss ratio (accuracy), kill counts, and kills per death.
  - **Candidates beyond those:** revives given, derelicts rescued, sectors cleared, parts found, damage taken, and companion kills.
  - **Where it shows:** on the join screen and on the "You're down" panel ([#47](https://github.com/starquake/voidmarch/issues/47)).
  - **Facts:** the server already sees kills (`EnemyDestroyed.by_player_id`), hits (`Hit`), shots (`Shot`), downs and revives.
  - **To decide:** per session, per weekend or all time (stored); for the whole server or by squadron; and how it fits #91's move of the HUD to UI.
  - **Mission stats** (2026-10-01, while testing [#108](https://github.com/starquake/voidmarch/pull/108)): "Also announce that a mission was finished. Maybe with mission stats who made the most kills, hit/miss ratio, kill/death ratio." The finished-mission announcement is built in #108. The stats belong here: per mission (the sector), shown on its "Mission complete" banner.
  - It needs a mockup first.

## Already in a ticket

- [x] Bumping so ships don't overlap, with a little damage: input on [#5](https://github.com/starquake/voidmarch/issues/5) (Milestone 4).
- [x] The order ring looks plain, and the HUD order line is confusing: [#35](https://github.com/starquake/voidmarch/issues/35) (mockups await sign-off).
- [x] Enemy bullets should stand out more than ours: [#36](https://github.com/starquake/voidmarch/issues/36), built in [#38](https://github.com/starquake/voidmarch/issues/38) (blue recolour and a blue glow, scaled with zoom).
- [x] Companions lost when a player drops for silence: [#34](https://github.com/starquake/voidmarch/issues/34).
- [x] Revisit whether focus overrides Hold fire, once the orders are playable: [#13](https://github.com/starquake/voidmarch/issues/13).
- [x] Companions reacting all at once: done in [#33](https://github.com/starquake/voidmarch/issues/33) (reaction times per companion).
- [x] Development servers should keep the production limits: done in [#33](https://github.com/starquake/voidmarch/issues/33).









