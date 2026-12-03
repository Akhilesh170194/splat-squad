# Splat Squad

A two-player online game inspired by the pen-and-paper "blind splat" game.

1. **Hide** – each player taps their sheet to hide 4 stick buddies.
2. **Splat** – take turns aiming at the other player's blank sheet. The splat smears a little, so you never land exactly where you aimed.
3. **Reveal** – the sheet folds and unfolds; a blot on a buddy knocks them out.

First to wipe out the other squad wins. Rematch keeps a running score.

## Play

Open the GitHub Pages site, tap **Create a room**, and send the invite link to your partner. Both players keep the page open while playing.

## How it works

- One static file: `index.html`. No build step, no backend.
- Players connect directly to each other (WebRTC) through [PeerJS](https://peerjs.com/); the free public PeerJS server is used only to introduce the two browsers.
- The room creator's browser is the referee: it checks turns, rolls the smear and decides hits, then sends each player only what they're allowed to see.
- Games are saved in each browser, so you can close the page and reopen the room from **Your games**.

## Deploy

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: `main` / `(root)`.
