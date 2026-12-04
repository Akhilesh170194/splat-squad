# Splat Squad

A two-player online game based on the pen-and-paper lipstick fold game.

**Classic** (default, like the original): one sheet folded down the middle, their half on the left and yours on the right.

1. **Draw** – each player taps their half to place stick buddies (4 by default; the room can pick 1 to 8). Both squads appear once you're both Ready.
2. **Dot** – on your turn, tap an empty spot on *your own* half.
3. **Fold** – the sheet folds and the dot prints at the mirror spot on their half. A blot on a buddy knocks them out.

The page is blank and the buddies are small, so judging the mirror spot is the whole skill.

**Blind** (house-rule option): squads stay hidden and you tap the other sheet directly to hunt for buddies.

First to wipe out the other squad wins. A pop-up shows the result, round stats and the loser's dare, while a cartoon winner teases the loser. Rematch keeps a running score.

### House rules (set in the room before anyone is Ready)

- **Game style**: Classic or Blind.
- **Power-ups** (on by default): once per round each – 💥 Big splat, ✌️ Double shot, and in Blind 📡 Radar (how many of their buddies are on the left vs right half).
- **Helmet buddy**: one buddy wears a helmet and takes two hits.
- **Move a buddy**: once per round, move one surviving buddy (secretly in Blind).
- **Turn timer**: 15 or 30 seconds, then a random splat.
- **Dares**: 18 built-in dares plus your own; one is picked for the loser.

Also: quick reactions (😂 😤 😘 😱 👏) and your own splat colour.

## Play

Open the GitHub Pages site, tap **Create a room**, and send the invite link to your partner. Both players keep the page open while playing.

## Play vs computer

No partner around? Tap **Play vs computer** (right under Create a room) and pick **Easy**, **Normal** or **Hard** in the pop-up. It runs entirely on your phone, with no internet needed after the page loads.

The computer plays fair. It hides its squad with the same fingerprint as a person and reveals it at the end, and it aims using only public clues: its own old splats, "so close" misses, radar counts and cracked helmets. Easy splats at random. Normal reads the clues. Hard reads them carefully and uses its power-ups well.

## How it works

- One static file: `index.html`. No build step, no backend.
- The two phones exchange moves through free public MQTT message servers (HiveMQ and EMQX) over secure websockets, which work on mobile data and Wi-Fi alike. The game connects to both at once and ignores duplicates, so one server being down doesn't stop play.
- **Hidden squads stay hidden.** Each phone keeps its own squad and never sends it during the round. At "Ready" it shares only a fingerprint (hash) of the squad plus a random salt. When a splat lands on you, your own phone works out the hits and reports them.
- **No fibbing.** At the end of the round both squads are revealed and checked against the fingerprints and every reported result; the game shows whether the round was fair.
- The room creator's browser keeps the shared game state (turns, splats, score). The latest state is kept on the server, so the other player sees it right away when they reopen the room.
- Room codes are not secret, and anyone who knows one can watch that room's messages. Squad positions are never in them.
- Games are saved in each browser, so you can close the page and reopen the room from **Your games**.

## Deploy

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: `main` / `(root)`.
