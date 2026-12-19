# Nailed It 🎯

Everyone attempts the same precision challenge at the same time — make a 95° angle,
stop the clock at 7.3s, tap exactly 17 balls, slice the fruit through the middle —
and the closest player wins the round — solving fast earns a speed bonus too. **32 challenges, 5 levels each**, soft-toy
looks, no accounts, no server to run.

## Play it

- **With friends (online):** one person creates a room and shares the 5-character
  code or the invite link. Up to 12 players, each on their own phone/computer.
- **Solo:** the full match against 7 clearly-labeled Ghost players.

Match lengths: **Quick (3 rounds)**, **Classic (9)**, **Marathon (15)** — always
three tiers, levels mixed inside each tier and rising overall, final round worth
double points. No challenge repeats inside a match, and the game remembers what
you've played lately (in your browser's local storage) so repeat sessions cycle
through all 32 challenges before repeating much. Rematches reshuffle everything
and nudge levels up a little.

## Host it on GitHub Pages (free, ~2 minutes)

1. Create a new GitHub repository (any name, e.g. `nailed-it`).
2. Upload the files in this folder — `index.html`, `README.md`, `.nojekyll` —
   to the root of the repo (drag-and-drop in the GitHub web UI works).
3. In the repo, go to **Settings → Pages**, set **Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`, and save.
4. After a minute your game is live at
   `https://<your-username>.github.io/<repo-name>/` — share that link.

That's it. There's no build step; `index.html` is the whole game. You can also
just open `index.html` from your computer to play solo (multiplayer
needs the page served over https, like GitHub Pages).

## How multiplayer works

Multiplayer is **peer-to-peer** (WebRTC via [PeerJS](https://peerjs.com), the
game's only external dependency, loaded from a CDN):

- The **host's device runs the match** — it picks challenges, enforces deadlines,
  and scores every attempt. Keep the host tab open until the podium; if the host
  leaves, the room closes and everyone is told.
- Guests join with the room code or an invite link (`…/?room=ABCDE`) and send
  only their attempt (a value, a drawn path, tap times…). The host recomputes
  every score from the input, so a guest can't just claim a perfect score.
- Timing challenges are measured by elapsed time **on each player's own device**,
  so network latency doesn't decide who was closest.
- If someone disconnects mid-round they're marked "away" and the round moves on
  without them. Late joiners wait for the next match (join from the lobby).
- Empty seats can be filled with labeled Ghost players (host toggle, on by
  default, up to 8 total) so small groups still get a lively reveal.

**Privacy:** no accounts, no analytics, no game server. Names and attempts travel
directly between players' devices; the public PeerJS broker only helps devices
find each other. Play history (for challenge variety) and your name/level
preferences stay in your own browser's local storage.

## Controls

Mouse or touch everywhere; big tap targets. Drag knobs and corners, draw with
pointer/finger, hold-and-release buttons, sliders, and STOP/JUMP taps. Space
works for hold buttons. Sound is soft WebAudio pops with a mute toggle (top
right) — the pitch-matching challenge needs sound on. Confetti and animations
respect `prefers-reduced-motion`.

Layout: game screens always fit the screen with no scrolling — sidebar + large
stage on desktop, stacked on phones, compact in landscape. Home and the
home screen scrolls like a normal menu.

## The 32 challenges

| # | Challenge | Skill |
|---|-----------|-------|
| 1 | Make an angle | drag |
| 2 | Draw a perfect circle | draw |
| 3 | Draw a straight line | draw |
| 4 | Find the midpoint | tap/drag |
| 5 | Stop the clock | timing |
| 6 | Hold exactly N seconds | hold |
| 7 | Stop the spinner at the top | timing |
| 8 | Intercept the ball | timing |
| 9 | Repeat the rhythm | listen + tap |
| 10 | Tap exactly N balls | tap (decoy colors at higher levels) |
| 11 | Count the dots | estimate |
| 12 | Memory grid | memory |
| 13 | Place the block X metres away | drag |
| 14 | How tall is the tower? | estimate |
| 15 | Stack to the height | hold |
| 16 | Cut the cake in half | drag |
| 17 | Fill the glass to X% | hold |
| 18 | Match the color | slider |
| 19 | Match the pitch | slider + sound |
| 20 | Jump onto the line | timing |
| 21 | Level the platform | timing |
| 22 | Throw onto the target | aim + hold power |
| 23 | Double the area | drag corner |
| 24 | Parallel or perpendicular? | rotate |
| 25 | Perfect square / equilateral triangle | drag corner |
| 26 | Stop the ring on the outline | timing |
| 27 | Balance the seesaw | place weights |
| 28 | Pendulum drop into the cup | timing |
| 29 | Cannon to the flag | hold power |
| 30 | Slice through the middle | swipe |
| 31 | Trace the wave | draw |
| 32 | Point at the hidden target | memory + aim |

## Levels & scoring

Every challenge has **5 levels**: Warm-up, Steady, Tricky, Expert, Master.
Higher levels shrink the scoring range and turn the design doc's difficulty
knobs — guides disappear, targets flash then hide, decoys appear, things move
faster, canvases tilt. In a match, tier 1 draws roughly levels 1–2, tier 2
levels 2–3, tier 3 levels 3–5 (shuffled within the tier, final round 4–5).

One scoring formula everywhere, so results always feel fair:

```
accuracy = round(1000 × e^(−3 × error ÷ range))
score    = accuracy + tier bonus + speed bonus   (×2 in the final round)
```

**Speed bonus:** up to **+250** for locking in fast, scaled by accuracy
(`250 × (time remaining fraction)^1.5 × accuracy/1000`), so a fast miss can't
beat a careful hit. The reveal shows each player's solve time and speed
bonus, and rounds rank by total score. Challenges where timing *is* the
skill — stop the clock, hold, spinner, intercept, rhythm, stack, fill, jump,
platform, ring, pendulum, cannon — and tap-exactly-N (already speed-gated)
don't double-count speed.

Tiers: **NAILED IT** (error ≤ 2% of range, +100 bonus, gold), So close! (≤ 8%),
Nice (≤ 20%), Not bad (≤ 45%), Whoa, far (above). Close is a win — near misses
still earn plenty, and there's never any red. Tap-exactly-N is gated: exact
count scores by speed, a wrong count by how far off you were.

## Tweaking / extending

Everything lives in `index.html`. Challenges are a registry (`CHALLENGES`):
each entry has `gen` (target generation), `error` (pure scoring math),
`perfect`/`poor` (test attempts), and `render` (attempt UI). Adding challenge
#33 means adding one entry — match, multiplayer, and reveal code don't change.
Pure logic is exposed as `window.__NAILED__` for testing in the console.
