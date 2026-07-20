# Changelog

## 1.0.0

Initial release & major enhancements:

- **Fart Curse (Bubble Guts)** — one random valuable per round glows red; the holder farts through their
  voice channel with matching voice vibrato, and is hunted by green-glowing Fart Goblins
  that vanish in a poof when the item is dropped. Audio output fixes ensure clean, audible farts.
- **The Klutz** — per-player damage tally, end-of-round Accident Report in chat, clown nose
  + [Klutz] nameplate on the round's worst offender (visible to all players).
- **Lottery Item** — yellow-glowing valuable whose value re-rolls every ~1.4s (from minus
  half its base up to 2× base × level), synced for all players; carnival music while held;
  "Lottery Amount" info label; cash-out announcements in chat.
- **Weenie Hiding Box** — purchasable stealth container; players squatting flat inside take no damage and are invisible to monsters.
- **Meltdown Contraband** — periodic loot race: a blue-glowing valuable's value (2.5× base)
  melts every second until the first grab locks it. Chat klaxons included.
- Host-authoritative state sync (heartbeat + on-change) over REPOLib networking.
- Full config: per-feature toggles, goblin count, fart timing, vibrato, cosmetic ID,
  contraband cadence.

- **Random Curse Pool (10 curses)** — the cursed item rolls one curse per round, hidden
  until first grab: Bubble Guts (mic farts + vibrato), The Tiny (half size + squeaky
  voice), The Jitters (erratic movement), Decay (health drain), Radiation (contagious
  toxic aura that spreads player-to-player), Confession (TTS blurts), The Sloth (slow-mo
  + deep voice), Helium (floaty + balloon voice), The Blind (tunnel vision), The Magnet
  (nearby loot dragged at the holder). All escorted by Fart Goblins; each toggleable.

- **Avatar Shrink Mechanic (Curse of the Tiny)** — multi-transform scaling system that scales
  body mesh, headgear, clown noses, cosmetics, and visual sub-transforms in unison with clean 1.0x restoration on release.

- **Blackout Protocol** — periodic 20s lights-out events: level lights die (player lights
  survive), nearby loot glows faintly, enemies receive investigate hints toward players.
- **The Snitch** — one unmarked valuable screams while carried: red pulse + all enemies
  pointed at the carrier; publicly unmasked after enough screams.
- **Extraction Roulette** — Barker's golden token gamble: each completed extraction rolls a haul modifier: x2/x1.5/x0.75/
  x0.5, 30s Monster Nap, or full-crew Healing Wave.

- **Custom Shop Items & Models**:
  - **Jumper Cables** — revive fallen teammates by transferring 25 HP; custom imported 3D model scaled to compact hand-held proportions.
  - **Portal Gun** — shoot two-way linked portals (orange exit, blue entry); custom imported 3D model scaled for clean visibility.
  - **Chaos Power-Up** — weapon spawn, full heal, flight, infinite stamina, followed by stamina crash.

- **Audio Subsystem** — recursive sound directory resolution and multi-format audio clip decoder (`.mp3`, `.wav`, `.ogg` with fallback decoding).

