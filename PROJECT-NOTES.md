# GrindTime Bowling: project notes

Wii-style bowling. The game shows on the TV, and phones are the controllers. Built by Kevin with Claude, Dec 2026.

## Links
- **Game (TV screen / solo on a phone):** https://kcq101.github.io/GrindTimeBowling/
- **Phone controller:** https://kcq101.github.io/GrindTimeBowling/play.html?r=CODE (the QR code on the TV opens this with the room code filled in)
- **TV receiver (Google Cast):** https://kcq101.github.io/GrindTimeBowling/?tv=1
- **Repo:** https://github.com/kcq101/GrindTimeBowling (GitHub Pages, deployed from `main`, root folder)

## Google Cast
- **Cast Application ID:** `7D7E48E1` (Custom Receiver, **published**, so no device registration is needed)
- **Receiver URL in the Cast console:** `https://kcq101.github.io/GrindTimeBowling/?tv=1`
- **Sender:** Chrome, `https://kcq101.github.io/GrindTimeBowling/`
- **Console:** cast.google.com/publish. Saving didn't work on the phone layout; use Desktop site mode or a computer.
- **Message namespace:** `urn:x-cast:com.grindtime.bowling`

## How it's meant to be played
1. On the phone (Android Chrome), open the game and tap **Cast to TV**, then pick the Google TV.
2. The TV loads `?tv=1` (lighter graphics). It sends its 4-letter room code back to the phone over Cast, and the phone opens the controller.
3. Friends (iPhones are fine) scan the QR code on the TV to join. Everyone should be on the same Wi-Fi. Up to 6 players.
4. Other ways to play: solo directly on a phone (on-screen ◀ ▶ ↖ ↗ buttons; drag down to pull back, flick up to bowl), or a laptop casting the Chrome tab with phones scanning the QR code.

## Files
- `index.html`: TV screen. three.js r128 (cdnjs) plus bloom post-processing (jsdelivr `three@0.128.0/examples/js`), 2D pin physics, 10-frame scoring, PeerJS host, lobby with QR code, Cast sender and receiver code. `CAST_APP_ID` is set near the top.
- `play.html`: phone controller. Join, ◀ ▶ move, angle buttons, mini lane (drag to move), red pad for swinging or flicking, and throw settings (Swing/Flick, swing power, flip hook).
- `alley.jpg`: Kevin's GrindTime alley reference image, used as the lobby background.
- Version label: `v18` (lobby fine print); `play.html` header shows `v9`.

## How it works
- **Phones ↔ TV:** PeerJS (WebRTC data channels through the free 0.peerjs.com signaling server). The TV is peer `glenlanes-<code>`.
- **Messages from the phone:** `hello`, `aim {x,a}`, `swing {on,th}` (live pull-back angle), `throw {id,speed,spin,x,a}`, `start`.
- **Messages to the phone:** `state`, `result`, `info {mph,hook}`.
- **Swing detection:** gyroscope peak in the last 220 ms sets the speed. Wrist twist around the forearm (measured against the gravity direction) sets the hook. A first-big-rotation axis drives the live backswing shown on the TV.
- **Physics:** units are meters. Real lane and pin dimensions; the hook ramps in after 9 m; a toppling-pin "domino" sweep. Tuned so pocket hits strike about 80–100% of the time, and head-on hits leave splits.

## Graphics modes
- **Full** (phone or laptop): bloom glow, 14 lights, soft shadows, reflections of the neighbor pins.
- **Clean Wii-style look** (used with lite; preview it anywhere with `?clean`): no sign (Kevin dropped it). Deep navy upper walls (wall badges removed at Kevin's request), warm wood wainscot with red and gold stripes, a dark ceiling with warm light discs, a near-black pinsetter backdrop for pin contrast, a dark number bar (6, 7 in red, 8) with marquee bulbs, gray dividers, light maple lanes, no tone mapping (brand colors converted from sRGB). Kevin found the first bright-white version too antiseptic.
- **Lite** (`?tv=1` on the Google TV, or `?lite` anywhere): Phong/Lambert shading, 3 lights, no bloom, shadows or lane reflections, 3 lanes (6–8), no wall photos or ducts, softer board lines, MSAA.
- **Kevin's Google TV:** gives web apps a 959×539 screen at 2× pixel density and caps at about 30 fps. With v15 it settles at about 1225×688, 30 fps. The TV's resolution probe steps up, keeps a step if fps holds, and remembers the ceiling where it got too slow. A readout line shows at the bottom left on the TV.
- Both modes adjust resolution automatically: sharpness drops when frames run slow (over ~21 ms) and rises with headroom (lite tops out at 1.5×).

## Look (based on Kevin's reference photo)
- Brick alley with a neon "GrindTime" script sign, two wall TVs (the right one shows a live "Now bowling" scoreboard), lanes 5–9 with ours as a red 7
- Pendant lamps, ductwork, and beams; blue-lit neighbor pin decks; glossy reflective lanes; chrome rails; blue LED accents; framed sepia photos

## Open items / next ideas
- **Cast works (Dec 5):** On Kevin's phone the full Cast SDK reports it isn't available, so casting goes through the backup launcher (Presentation API `cast:7D7E48E1`). Kevin then types the TV's code into the controller. PeerJS works on the Google TV. The lobby's "Test: can my phone see the TV?" button casts Google's default receiver to tell Wi-Fi problems apart from app problems.
- **Dec 5:** The first cast was laggy and pixelated on a big TV, so lite mode and adaptive resolution were added (v11). Waiting on Kevin's feedback. If input delay (rather than choppy frames) is still a problem, consider sending phone↔TV messages over the Cast channel instead of PeerJS.
- **Untested:** the real swing feel on a phone (power and hook direction). Kevin has only played with finger flicks so far.
- Ideas Kevin hasn't chosen yet: animated TV screens, a ball return with a ball rack, a bowler's arm during the swing, crowd/cheer sounds on strikes.
