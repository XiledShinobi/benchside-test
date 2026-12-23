# Benchside

**Webcam play for physical Pokémon TCG decks.** You point a phone or webcam down at your playmat, send a friend a link, and play paper Pokémon TCG over live video. Your opponent cuts your deck like at a real table, and coin flips use shared randomness, so neither player picks the result alone.

🔗 **Live prototype:** https://xiledshinobi.github.io/benchside-test/

> ⚠️ This is an early prototype. It's for adults (18+) playing with people they know. There are no accounts or moderation yet, so matching with strangers is turned off.

---

## Features

- **Invite links.** Start a room and send the link, or share its 4-character code.
- **Quick match (turned off for now).** Pairs players queued for the same format. It comes back once accounts, blocking and reports are ready.
- **Peer-to-peer video and audio.** Streams go directly between the two players when their networks allow it, and fall back to PeerJS's shared relay servers when they don't.
- **Prize and turn tracking.** Both screens stay in sync, with undo.
- **Fair coin flips.** Both players add to the randomness, and both screens show the same proof code.
- **Deck cuts.** Shuffle on camera, then your opponent picks where to cut. They can also pass, or cut without being asked.
- **Reconnects after a drop.** If the call cuts out, both players are brought back together with prizes and turns saved.
- **Deck count requests.** Ask your opponent to count their deck face-down on camera.
- **Match recording.** Saves your opponent's video to your device, and tells them they're being recorded.
- **Game log and chat.**
- **Phone-friendly.** Lets you switch between the front and back camera, and keeps the screen awake during a match.

## How the anti-cheat works

### Coin flips: commit-reveal randomness

A normal "random" button can't be trusted when one player's device generates the result. Benchside uses a **commit-reveal protocol**, so neither player can choose the outcome alone:

1. **Player A** generates a secret random value `rA` and sends only its SHA-256 hash, `H(rA)`. This is the *commitment*.
2. **Player B** generates `rB` and sends it in the open.
3. **Player A** reveals `rA`.
4. **Player B** checks that `H(rA)` matches the commitment. If it doesn't, Player B's app throws out the result and warns Player B.
5. Both devices compute the result from `SHA-256(rA | rB)` and show the same **proof code**.

A can't change `rA` after seeing `rB` because it's locked in by the hash. B can't aim for a result because B never sees `rA` before sending `rB`.

### Shuffling and cutting

This works like an in-person match:

1. Shuffle face-down on camera, then tap **Ask for a cut**.
2. Your opponent picks how many cards (1–40) go from the top to the bottom, or passes.
3. You make that cut on camera and draw.

You don't know the number until after you've shuffled, so putting your best cards on top doesn't pay off.

## Tech

- A single static HTML file with no build step and no backend.
- [PeerJS](https://peerjs.com/) handles WebRTC signaling. It uses the free public PeerJS server, Google's STUN server and PeerJS's shared TURN relays.
- The Web Crypto API provides SHA-256 hashing and secure random numbers.
- MediaRecorder saves match recordings and the Screen Wake Lock API keeps the screen on.

## Run it yourself

The camera and Web Crypto only work on **https** or **localhost**.

- **GitHub Pages:** Fork this repo, go to **Settings → Pages**, and deploy from the `main` branch.
- **Locally:** Run `python3 -m http.server` in the repo folder and open `http://localhost:8000`.

To test, open the site on two devices, create a private room on one, and join with the code on the other.

## Known limitations

- **Strict networks may block video.** Some campus or work Wi-Fi blocks peer-to-peer connections. The shared free relays may not always get around that; a dedicated TURN server would be more reliable.
- **A coin flip can be abandoned.** The player who starts a flip learns the result first, so a modified copy of the app could hide a bad one. The other player is told when a flip starts and gets a warning if no result arrives within 10 seconds, but the app can't force the reveal.
- **A cut isn't a shuffle.** It moves a stacked section but doesn't break it up, so watch your opponent's shuffle too.
- **Reconnecting needs both pages open.** Closing or reloading the page ends the match, and the app stops trying after 3 minutes unless you tap **Try again**.
- **Reports stay on your device.** There's no moderation backend yet.
- **No accounts or reputation system yet.** The 18+ check is only a tick box.
- **A direct call can reveal your IP address** to the other player.
- **Hidden information isn't verified.** Hands are on the honor system, the same as in person.

## Roadmap

- [ ] Backend for accounts, reports and a real matchmaking queue
- [ ] Dedicated TURN server for restrictive networks
- [ ] Age verification and moderation tools
- [ ] Player reputation and match history
- [ ] Card recognition to check registered decklists
- [ ] Support for other TCGs (Lorcana, Magic, Yu-Gi-Oh!)

## Disclaimer

Benchside is a fan-made project and is **not affiliated with, endorsed by or sponsored by** Nintendo, The Pokémon Company, Creatures Inc. or GAME FREAK. Pokémon is a trademark of its respective owners. The project uses no official card images, logos or game assets, and players use their own physical cards.

## Author

Made by **Adam Kotynski** ([@XiledShinobi](https://github.com/XiledShinobi)), Information & Cybersecurity Technology student at East Carolina University.
