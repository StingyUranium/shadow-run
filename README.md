# Shadow Run: City Chase

A hidden-movement chase game for 2 to 6 players. One player is **Shadow**, a fugitive moving in secret through the 108 stations of Harborlight City. Everyone else controls up to five **detectives** who work together to corner Shadow before the last round.

The whole game is one HTML file. There is nothing to install or build: open it in a browser and play.

---

## Contents

1. [Quick start](#quick-start)
2. [Files](#files)
3. [Ways to play](#ways-to-play)
4. [Rules](#rules)
5. [The screen](#the-screen)
6. [Controls and keyboard](#controls-and-keyboard)
7. [Online play in detail](#online-play-in-detail)
8. [Computer players](#computer-players)
9. [Saving and resuming](#saving-and-resuming)
10. [The city map](#the-city-map)
11. [Accessibility](#accessibility)
12. [Requirements and browser support](#requirements-and-browser-support)
13. [How the code is organised](#how-the-code-is-organised)
14. [Troubleshooting](#troubleshooting)

---

## Quick start

1. Open `Shadow Run - City Chase (revised).html` in Chrome, Edge, Firefox or Safari.
2. Type your name.
3. Pick one of the three modes:
   - **Play vs computer** to practise alone. You start as Shadow against three computer detectives.
   - **Pass and play** to share one phone or computer between players.
   - **Play online** so everyone uses their own device.
4. In the briefing room, choose who plays Shadow, the game length and the ticket rules, then tap **Start the chase**.
5. On your turn, tap a glowing station. That's the whole move: the ticket is picked for you.

---

## Files

| File | What it is |
| --- | --- |
| `Shadow Run - City Chase (revised).html` | **The current game.** Light theme, redesigned interface. |
| `Shadow Run - City Chase (revised, dark).html` | The same redesign in the dark night-city theme. |
| `Shadow Run - City Chase (revised, pre-UI).html` | The revised game before the interface redesign. |
| `Shadow Run - City Chase (backup).html` | An older backup. |
| `Shadow Run - City Chase.html` | The original version. |

All versions share the same rules, so a game saved in one can be resumed in another (see [Saving and resuming](#saving-and-resuming)).

---

## Ways to play

### Play vs computer
A solo game on one device. You start as Shadow, and one computer player controls three detectives. In the briefing room you can make yourself a detective instead, add more computer players or change how many detectives each one controls.

### Pass and play
Everyone shares one device. Add each person by name in the briefing room. When the turn passes to a different person, a full-screen cover hides the board and says who should take the device. Nothing secret is shown until that person taps **I'm *name*, show my turn**. If there is only one human (everyone else is a computer), the cover is skipped.

### Play online
Each player uses their own device. One person taps **Create a room** and shares the six-character room code or the invite link. Everyone else enters the code and taps **Join room**, or just opens the invite link. See [Online play in detail](#online-play-in-detail).

---

## Rules

### Setup
- 2 to 6 players. One plays Shadow. The others share 1 to 5 detectives between them, and one person can control several detectives.
- Every piece starts on a random station from a fixed list of 22 start stations. No two pieces share a start.
- Shadow's starting position is secret.

### Game length and reveal rounds

| Length | Rounds | Shadow is revealed after moving in rounds |
| --- | --- | --- |
| Quick | 12 | 3, 6, 9, 12 |
| Full | 24 | 3, 8, 13, 18, 24 |

Reveal rounds are shown in gold (amber) on the ticket strip.

### Turn order
Each round, Shadow moves first, then each detective in order (Blue, Orange, Violet, Teal, Gold).

### Moving
- A move goes along one line from your station to a neighbouring station, and uses one ticket of that line's type.
- **Taxi** (yellow lines): short street hops.
- **Bus** (green lines): longer routes.
- **Tube** (red lines): fast, long jumps across the city.
- **Ferry** (blue dashed lines across the river): Shadow only, with a Black ticket.
- Detectives can't move onto a station another detective is on.
- A detective with no legal move skips their turn.

### Tickets

| | Taxi | Bus | Tube | Black | Double move |
| --- | --- | --- | --- | --- | --- |
| Shadow | 4 | 3 | 3 | 1 per detective | 2 |
| Each detective, limited tickets | 10 | 8 | 4 | – | – |
| Each detective, unlimited tickets | ∞ | ∞ | ∞ | – | – |

- **Every ticket a detective uses is handed to Shadow**, so Shadow's supply grows during the game.
- **Unlimited** is the easier setting for detectives. **Limited** is the classic setting, where running out of tickets matters.

### Shadow's tricks
- **Black ticket.** Works on any line, including ferries, and hides which transport Shadow used: the travel log just shows "Black". If a station can only be reached by Black ticket, it is used automatically. Switch **Black ticket** on to use it anywhere.
- **Double move.** Switch **Double move** on before your first move and you move twice in one round. Both moves share one stub on the ticket strip, so the game doesn't get longer. On a reveal round both stops are revealed. Double move is only offered when a second move will actually be possible.
- **Choosing a ticket.** When two ordinary tickets reach the same station (for example Taxi or Bus), Shadow is asked which to use, because detectives see the ticket.

### What detectives know
- Every ticket Shadow uses, in order (the ticket strip).
- Shadow's exact station after each reveal round ("Last seen" on the map).
- Where every detective stood when Shadow moved.

From this the game works out every station Shadow could be on and marks them with dashed amber circles. A label on the map shows the count, or names the exact station once only one is left.

### Winning
**Detectives win if:**
- a detective lands on Shadow's station, or
- Shadow has no legal move on their turn (trapped).

**Shadow wins if:**
- they are still free when the last round ends, or
- every detective is stuck with no legal move.

---

## The screen

### Turn banner (top)
- Whose turn it is, with that piece's coloured disc. The banner glows when it's your turn.
- What to do next, plus a warning when this round will reveal Shadow.
- The last thing that happened, for example "Detective Blue took the Bus to 45."
- On Shadow's turn: **Black ticket** and **Double move** toggles, each with how many are left.
- **Suggest a move** (labelled **Hint** on small phones).

### Ticket strip
One paper stub per round showing the ticket(s) Shadow used, and the station on reveal rounds. Upcoming reveal rounds are outlined in amber, and the current round is outlined. The newest stub stamps in when Shadow moves. On the left: the round number and when Shadow is next revealed.

### Map
- **Glowing stations** are where you can move. The glow is the colour of the ticket that will be used, and the ticket name is written underneath. Every other station is dimmed while it's your turn.
- **Pieces**: detectives are coloured discs numbered 1 to 5. Shadow is a black disc marked S, visible only to the Shadow player until the game ends.
- **Last seen**: an amber ring with a label.
- **Shadow could be here**: dashed amber circles. Turn them off in the map key.
- **Move traces**: each move briefly draws a line from the old station to the new one.
- **Shadow's trail**: the Shadow player sees a faint dotted line of their own last few stops. Detectives never see it.
- **Map key** (bottom left) can be folded away.
- **Map buttons** (bottom right): ◎ centres on the piece that is moving, + and − zoom, **Fit** shows the whole city.

### Side panel
Three tabs:
- **Team**: every piece with its owner, station and tickets left. The piece that is moving is highlighted.
- **History**: every move, newest first.
- **Chat**: messages to everyone in the game. An amber dot appears when there's a message you haven't seen.

On phones the side panel is a bottom sheet. Tap a tab to open it, tap the same tab again (or the map) to close it.

### End of game
A result screen shows who won and why, with stats: rounds played, times Shadow was seen, Black tickets used and double moves used. **Replay Shadow's route** folds the result away and plays Shadow's whole path on the map, with Play/Pause, step back, step forward and a **Result** button to come back. **Back to lobby** starts a new game with the same players (host or one-device games only).

---

## Controls and keyboard

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Move | Tap a glowing station | Tab to a station, then Enter or Space |
| Pan the map | Drag | – |
| Zoom | Scroll wheel, pinch, or + / − buttons | Tab to the + / − buttons |
| Switch side-panel tab | Tap the tab | Left and Right arrows on the tabs |
| Close a dialog | Tap Cancel / Got it | Escape (on dialogs that can be cancelled) |
| Sound on/off | 🔊 button in the header | – |

---

## Online play in detail

- Online play uses **PeerJS 1.5.5** (loaded from unpkg with an integrity check) and WebRTC to connect browsers directly. It needs an internet connection.
- **The host's device is the referee.** It holds the full game state, including Shadow's real position, and sends each player only what they're allowed to see. A technically minded host could look up Shadow's position in the browser's developer tools, so **for fair play let the Shadow player host**.
- **Invite link**: **Copy invite link** in the briefing room copies a link ending in `?room=CODE`. Opening it fills in the room code and opens the online panel.
- **Room limits**: up to 6 players. New players can only join before the game starts.
- **Reconnecting**: rejoin with the **same name from the same browser** and you get your seat back. A private token saved in that browser proves it's you, so nobody else can take your name.
- **Dropped players**: the host checks every 5 seconds whether each guest is still there. A guest who misses three checks in a row is marked offline. While anyone is offline the game pauses, and the host can tap **Computer plays for *name*** so the game carries on. The player takes their seat back by rejoining.
- **If the host leaves**, the room ends for everyone. Guests see a **Reconnect** option if the connection drops.
- **Chat** is limited to 5 messages per 10 seconds per player, and keeps the last 80 messages.

---

## Computer players

- Add them with **Play vs computer** or **Add a computer player** in the briefing room. Remove one with ✕ before the game starts.
- Computer players can play Shadow or detectives.
- They only see what a person in the same seat would see. Computer detectives don't know where Shadow really is.
- **Detectives** move towards the stations Shadow could be on, pounce when the possibilities are few, and spread out to cover more ground.
- **Shadow** keeps its distance from detectives, prefers stations with escape routes, uses Black tickets just after a reveal or to hide tube rides, and uses a double move when every single move would leave it next to a detective.
- **Suggest a move** uses the same logic to point you to a good station.

---

## Saving and resuming

- **One-device games save automatically** after every move, in the browser's local storage. Close the tab any time and choose **Resume your game** on the home screen.
- The save is deleted when the game ends or when you leave it.
- Online games are not saved. Players rejoin the running room instead.
- The sound setting is remembered too.

Storage keys used: `shadowRun:local` (saved game), `shadowRun:sound` (sound setting), and `shadowRun:<ROOM>:<name>` (online reconnection tokens).

---

## The city map

Harborlight City is an original map built in code, so it is identical on every device.

- **108 stations**: the north bank is stations 1 to 60 and the south bank is 61 to 108.
- The **Harborlight River** runs between them.
- **Taxi** streets link nearby stations on each bank, plus **four road bridges** (50–62, 53–65, 56–68, 59–71).
- **Bus** routes run along rows and columns of the city.
- **Tube** lines make long jumps.
- **Three ferries** cross the river (49–64, 54–70, 58–72), for Shadow only.
- Districts: Northgate, Old Quarter and East Market in the north; South Docks, Crown District and Lighthouse in the south.

---

## Accessibility

- Every move can be made with the keyboard. Only reachable stations are in the Tab order.
- Each station has a screen-reader label with its number, its transport lines and how you'd move there.
- The latest move is announced to screen readers. The ticket strip has a spoken description of each round.
- Dialogs keep keyboard focus inside them and return it afterwards.
- Visible focus outlines throughout. Touch targets are at least 44 px.
- Animations are turned off when your system asks for reduced motion.
- Layout adapts from large desktop screens down to small phones, including phone notches.

---

## Requirements and browser support

- Any current browser: Chrome, Edge, Firefox or Safari (desktop or mobile).
- **Single-device and vs-computer games work offline.** Online play needs internet access to load PeerJS and connect players.
- The display font is Bahnschrift (built into Windows). Other systems fall back to DIN Alternate, Roboto Condensed, Arial Narrow or the system font.

---

## How the code is organised

Everything is in the one HTML file: styles in the `<style>` block, layout in the HTML, and the game in one `<script>`, split into labelled sections:

| Section | What it does |
| --- | --- |
| `MAP DATA` | Builds the stations, lines, start stations and game lengths. A seeded random generator makes the map the same everywhere. |
| `GAME RULES` | Pure functions for legal moves, applying a move, double moves and win checks. |
| Hidden-information filter | `filteredState` gives each player only what they may see; `possibleSpots` works out where Shadow could be. |
| `NETWORK` | Hosting, joining, reconnection, heartbeat checks, chat and the single source of truth on the host. |
| `RENDER` | Draws the map, pieces, banner, ticket strip, tabs and result screen. |
| `COMPUTER PLAYERS` | The detective and Shadow AI. |
| `SAVE & RESUME` | Local saving for one-device games. |
| `SOUND` | Small synthesised sound effects (no audio files). |
| `UI / LOBBY CONTROLS` | Buttons, tabs, the bottom sheet, route replay and the invite link. |

The theme's colours are CSS variables at the top of the `<style>` block (`--night`, `--slate`, `--accent`, `--lamp`, the transit colours and so on), so the look can be adjusted in one place. The map's own colours are set in `drawBase()`.

---

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "PeerJS could not load" | You're offline or a network blocks unpkg.com. Play on one device, or try another network. |
| "Could not reach the host" | Check the room code, and that the host still has the game open. |
| "Name taken" | Someone in the room already uses that name. Pick another, or rejoin from the browser you used before. |
| Game shows "Game paused" | A player dropped out. Wait for them, or (host) tap **Computer plays for *name***. |
| Start button is greyed out | The note under it says why: too few players, someone offline, or more than 5 detectives in total. |
| No sound | Tap anywhere first (browsers only allow sound after you interact), and check the 🔊 button. |
| Resume button missing | Saves only exist for unfinished one-device games in this browser. Private browsing doesn't keep them. |
