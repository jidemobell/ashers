# Asher & the Secret Santa House — Slice 1

A tiny, playable 3D slice of the Christmas mission. Single-page Three.js app, no build step; `three.js` is vendored in `vendor/`.

## Run

```bash
cd asherfiner
python3 -m http.server 8123
# open http://localhost:8123
```

(A local server is needed because ES modules / the import map don't load from `file://`.)

## Controls

| Input | Action |
| --- | --- |
| `W A S D` or `↑ ↓ ← →` | ride & steer Comet the bike |
| **Mouse / touch** | hold on the world and Comet rides toward the cursor (also when the cursor is on Mum or something up the hill — the bike rides uphill to it); release to coast. Inside the Corner Store / Community Hall, hold on the floor (or on the item / seat you want) and Asher walks toward the cursor |
| **Click the prompt pill** (or the yellow **Do** button) | pick up supplies, set them out, use the Card Desk, talk to friends / Mum, give Mum the treats, walk into the Corner Store, pick up treats inside, walk into the Community Hall and sit down next to Mum |
| **Click things in the 3D world** | click friends to say hi, click a supply to pick it up, click the crate to deliver, click the Card Desk to write/view the card (works from a few steps away, otherwise a nudge tells you to ride closer) |
| On-screen buttons (bottom-right) | five compact icon-only buttons: **Bell**, **Look** (toggle look-closer), **Do**, **Reset**, **Chat** (message Mum & Dad — see below); the Look button and the Cognition pill hide while inside the Corner Store |
| `Space` | ring the bell |
| `E` | pick up supplies / set them out / talk to the Card Desk |
| `C` or `F` (hold), or click **Look** / the Cognition pill | **Cognition — look closer**: beams, rings and name tags appear on nearby clues; the bike slows and the camera focuses |
| `R` | back to the plaza |
| `Esc` | close an open card/panel |

Keyboard input accepts both physical key codes and logical keys, so WASD and arrows work across layouts and embedded browsers. Movement pauses while a card panel is open and resumes after closing.

**Mouse riding + clicking** work together, forgivingly for young players:
- Holding the mouse button always rides toward the cursor — including when the press starts on Mum, a friend, an item, the store door or the hall doors (that is how a child rides toward what they can see). Pointing at something above the horizon (Mum waving on the hill, the hill top) rides in that direction too.
- Releasing without dragging (under ~16 px) counts as a click on whatever the press started on, **however long the press was held** — a slow press-and-hold on Mum still opens her dialog, and the game remembers what was under the cursor when the button went down (so a camera that moved during the ride can't make the click miss).
- Clicking near Mum (within ~70 px of her on screen) counts as clicking her. While she is stepping out of the house she is already clickable.
- Dragging (moving more than ~16 px while held) is a ride only — no accidental clicks.
- Saves from older builds are repaired on load (e.g. a half-finished errand can always be completed).

## The snowy hill

The hill under the Secret Santa house is real rideable terrain: Comet slows to a crawl going uphill, tilts with the slope, and glides down. You can ride up the dome and all the way around to the back of the house — only the house + plinth in the middle is solid. The camera stays out of the house and above the snow.

## Collisions

Everything solid blocks the bike: pines (radius covers the branches, not just the trunk), the big Christmas tree, houses and the hall, lampposts, snow mounds, the party-supplies crate, the Card Desk, and the hill house/plinth. Movement is sub-stepped (max ~0.16 units per step) with circle push-out, so even at Delivery Dash speed nothing can be tunneled through.

When the bike bumps into something it **keeps some momentum and slides around it** (it steers along the obstacle instead of stalling nose-first), so holding the mouse on a far-off goal that is behind a building — e.g. riding from the Corner Store back to the hill past the Community Hall — carries the bike around the building rather than crawling to a stop.

## Friends at the far end of town

At the far corner of town (24, 26) three friends — Maya, Theo and Remi — hang out around a flickering campfire with a warm beacon and a "Friends" label so they can be spotted from across Mistlewick. When Asher rides near they wave and a "Hi, Asher!" speech bubble pops up. Talking to them (click them directly in the 3D world, click the prompt, or press `E`) opens a dialog where they give Asher the **tip**: *ride to the house on the hill* ("you can pedal right up the snowy slope and around the back — look for the blue star!"). Accepting the tip:
- pops a blue **Tip banner** at the top of the screen and updates the mission note,
- lights a soft **blue beam + floating blue star** over the Secret Santa house on the hill,
- completes automatically when Comet rides onto the snowy hill (banner hides, toast confirms), changing the friends' dialog and mission note afterwards.
They also remind him about the Community Hall crate and the Card Desk if he visits again. The campfire and friends are solid (collider radius 2.0) and Escape closes their dialog.

## Delivery Dash (spice-up after the 4th item)

Collecting the fourth supply triggers a 45-second **Party Bell** countdown:
- Comet gets a **speed boost** (top speed ~14.5 on flat ground) with a wider camera FOV and a glowing golden/blue/pink **sparkle trail**.
- A golden **beacon** rises over the Community Hall crate, and an **arc of glowing stars** shows the way from where you found the last item to the crate.
- HUD countdown pill (turns urgent under 10 s, soft ticks for the last 5 s).
- Deliver before the bell → extra confetti, **Delivery Star** bonus shown on the completion card. If the bell rings first, nothing is lost — the hall just waits, and you can still deliver normally (no Delivery Star).

## Missions

1. **The Room Before the Party** — find the four party supplies around Mistlewick (Streamers by the big tree, Storybook by the Library, Cocoa Mug by the Bakery, Paper Lantern by the east lamp) and set them out at the Community Hall crate. The hall lights, bunting and string lights come on — **but the double doors stay shut** until Mum's treats arrive.
2. **The Card Before Christmas** — a real-world task wired into the story, available **any time** at the Card Desk beside the hall. Asher writes **two sentences** for the Christmas card in the modal and seals it. Once **both** the hall is ready and the card is sealed, the Secret Santa house on the hill wakes up (star, beam, lit windows, confetti) and **Mum appears on the hill**, waving with a "Mum: Asher! Come here!" bubble. The sealed card is displayed on screen (write it down / copy it — there is no in-app print button).
3. **Mum's Errand** — ride up the snowy hill, talk to Mum (click her, the prompt, or `E`) and she sends Asher on an errand: **ride to the Corner Store on the west side of town** (green roof, striped awning, produce crates, gold star beacon). Press `E` / click the prompt at the door to **walk inside**: the camera fades in to a warm little shop where Asher is on foot (WASD / arrows to walk and turn; the shop list top-left tracks Mum's list). Find the three treats — **Party Cake** and **Birthday Candles** on the display tables, **Party Hats** on the shelf along the left wall — and pick each up with `E`, the prompt, the Do button, or by clicking it (walk closer first if it's out of reach). A counter with a shopkeeper and decoy goods (bread, tins) keeps it feeling like a real corner store. When all three are ticked off they appear in Comet's basket and a toast sends Asher to the EXIT doorway (walk into it and press `E` / click the prompt; if something is still missing the prompt lists how many treats remain).
4. **Back to Mum** — after the first errand Mum walks back into the hill house to get ready (she is no longer standing on the snow — ride up to the house and a hint reminds Asher where the Corner Store is). Once Asher has the treats and rides back up the hill, **Mum steps back out of the front door**, waving ("Mum: You're back! Over here!"). She can be talked to **the moment she appears in the doorway — even while she is still walking over** (click her anywhere near her body, the prompt pill, or `E`; clicking her as she walks back in earlier just gives a hint of where she went). She says **"Thank you, Asher!"**: the treats are handed over and she tells him to **head to the Community Hall** for the party — then she heads off inside to the party herself.
5. **The Party Begins (To be continued…)** — a gold beacon now shines over the Community Hall. Ride up to the doors and they swing open with confetti; press `E` / click the prompt to **walk inside**. The hall is a real interior: red carpet runner, a stage with curtains, a big lit tree, a "Merry Christmas, Mistlewick!" banner, string lights and paper lanterns, party tables with plates and cups, and the treats Asher fetched laid out on the party table. **Children are playing around the party in the backdrop** — the three friends from the campfire (Maya, Theo, Remi) are dancing in a little ring on the right, two more children hop and wave in front of the stage, and two more hang around the party tables; they hop, sway, wave their arms and are solid so Asher can't walk through them. Mum is already there, waving beside a special chair with a gold ring, a floating star and a "Your seat" label ("Mum: Over here, Asher!"). Walk over to the chair and press `E` / click Mum or the chair to **sit down next to Mum** — confetti falls, the mission ticks its final box and a **"To be continued…"** card appears. "Keep riding" (or `Esc`) walks back out to the plaza, where the lit town is free to ride around.
6. **Visit the party again** — after the ending the hall doors stay open: ride up to the Community Hall and press `E` / click the prompt (or the hall) to walk back in. The party is still going — the children keep playing and Mum waves — and Asher can wander around, sit next to Mum again (which replays the "To be continued…" card) or walk back into the doorway and press `E` to head back outside.

## Session persistence

The whole ride is saved in the browser (`localStorage` key `asherfiner-session-v1`) and restored on the next visit:

- collected supplies (+ basket tokens and hidden world items), hall delivered + town decorations, card sentences + sealed state, hill house awake, friends' tip received / hill visited, Mum met / treats picked up / treats handed back to Mum (`mumThanked`) / hall doors opened + ending, which store items are already in the basket (`shopPicked`), Delivery Dash active with remaining time + Delivery Star bonus, and the bike's position + heading.
- Reloading while inside the Corner Store or the Community Hall drops Asher back outside in town with every treat already picked up still picked (interior positions are not saved). Old saves from before the hall ending (ended = true) are upgraded to `mumThanked` automatically.
- **Autosave** every 2.5 s while riding, plus immediately on every mission event, on tab hide (`visibilitychange`), and on page close (`pagehide`).
- **Welcome back screen**: when a saved ride exists the title button becomes **Continue your ride**, shows a progress line (e.g. `Saved ride: 2/4 supplies · hill tip`), and offers **Start fresh** to wipe it.
- **Expiry**: a saved ride untouched for more than `SESSION_TTL_DAYS` days expires and the game starts fresh. The window is refreshed on every autosave, so it counts days of inactivity.
- If the page is closed during a Delivery Dash, continuing restores the countdown with the time that was left.

## Chat with Mum & Dad (Mistlewick Mail)

A little chat so Asher can send a message to Mum & Dad from inside the game — and they can answer him:

- **Where:** the speech-bubble button at the end of the round buttons at the bottom-right (after Bell · Look · Do · Reset). It is there everywhere in the game (town, Corner Store, Community Hall).
- **Asher writes:** click the bubble, type in the box and press **Enter** or the **Send** button (up to 500 characters; Shift+Enter adds a new line). His messages appear as gold bubbles on the right, stamped with the time.
- **Mum & Dad reply:** open the same page on the same computer, click the chat bubble, tap the **Mum & Dad** tab at the top of the chat, type the answer and press **Send** — it appears as a blue bubble on the left. Tap **Asher** to go back to his side (the hint line under the box always says who you are writing as).
- **Unread badge:** when there is a reply Asher hasn't read yet, the chat button shows a red number badge (e.g. `1`). Opening the chat clears it.
- **Saved for a few days:** the whole conversation is kept in this browser's `localStorage` (key `asherfiner-chat-v1`) and lives for `SESSION_TTL_DAYS` (7) days of inactivity — the same rule as the game session. Opening the chat or sending a message refreshes it. The last 120 messages are kept. "Start fresh" on the title screen only clears the game progress, not the chat.
- **On this device only:** the chat is stored in this browser profile — there is no server, so Asher and the grown-up use the same computer/browser to write and reply. Message text is shown as plain text (HTML is escaped), and typing in the chat never moves the bike or triggers game keys — the game simply pauses while the chat window is open (`Esc` or "Back to the game" closes it).

## HUD

- **Mission panel (top-left)** is collapsed by default to a compact pill showing the mission kicker, title, progress (`0/4`, `5/6`, …) and a chevron. Click it (or the pill) to reveal the full description, checklist and note; click again to fold it away. The panel hides entirely while Asher is inside the store or the hall — each interior shows its own small checklist card (Corner Store / Mum's list, Community Hall / Party time).
- **Controls (bottom-right)** are minimal circular icon buttons (Bell, Look, Do, Reset) with tooltips; the **Cognition pill** (top-right) is just an eye icon, the hint and the `C` keycap.
- All HUD icons — mission flag, checklist ticks, eye, bell, cursor, house, magnifier, star, store items, EXIT sign — are inline SVG, not emoji. Text sprites in the 3D world ("Hi, Asher!", "Mum: Asher! Come here!", labels, signs) are plain text too; the only glyphs left are the arrow-key hints in the controls bar.

## Parent knobs

- **Reminder wording**: edit the `CARD_REMINDER` constant near the top of the `<script type="module">` block in `index.html`.
- **Session lifetime**: edit `SESSION_TTL_DAYS` (default `7`) right below `CARD_REMINDER`.
- **Save key**: `SESSION_KEY` (`asherfiner-session-v1`). A previously saved `asherfiner-card` key is migrated into the session automatically, then removed.
- The card's two sentence starters ("something you noticed this Christmas…" / "something or someone you're thankful for…") live in the labels in `#cardOverlay`.

## Files

- `index.html` — the whole game (scene, bike physics, Corner Store and Community Hall interiors, HUD, card modal, session persistence)
- `vendor/three.module.min.js` — three.js r160
- `README.md` — this file

## Not in this slice yet

- Birthday mission (the loop flips: Asher *plans* a surprise party instead of receiving one) — the hall doors stay closed at "To be continued…" until then
- Friends joining the ride, the Rube Goldberg wrapping machine, the second door in house
- Real academics/logic puzzles beyond the "look closer" collecting loop
