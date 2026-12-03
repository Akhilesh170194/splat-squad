# Splat Squad

A two-player online game inspired by the pen-and-paper "blind splat" game.

1. **Hide** – each player taps their sheet to hide their stick buddies (4 by default; the room can pick 1 to 8).
2. **Splat** – take turns aiming at the other player's blank sheet. The splat smears a little, so you never land exactly where you aimed.
3. **Reveal** – the sheet folds and unfolds; a blot on a buddy knocks them out.

First to wipe out the other squad wins. Rematch keeps a running score.

## Play

Open the GitHub Pages site, tap **Create a room**, and send the invite link to your partner. Both players keep the page open while playing.

## How it works

- One static file: `index.html`. No build step, no backend.
- Players connect directly to each other (WebRTC) through [PeerJS](https://peerjs.com/); the free public PeerJS server is used only to introduce the two browsers.
- **Hidden squads stay hidden.** Each phone keeps its own squad and never sends it during the round. At "Ready" it shares only a fingerprint (hash) of the squad plus a random salt. When a splat lands on you, your own phone works out the hits and reports them.
- **No fibbing.** At the end of the round both squads are revealed and checked against the fingerprints and every reported result; the game shows whether the round was fair.
- The room creator's browser keeps the shared game state (turns, splats, score) and relays it to the other player.
- Games are saved in each browser, so you can close the page and reopen the room from **Your games**.

## Deploy

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: `main` / `(root)`.
