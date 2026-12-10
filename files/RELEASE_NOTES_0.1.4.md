# TrashTalk — Pre-Alpha 0.1.4

### What's New Since 0.1.0
- **New Title Screen & Menus**: A redesigned black-on-white title screen with `Play`, `Customise`, `Store` (coming later), `Options`, and `Exit`. A **How to Play** manual is in the bottom-right corner.
- **Waiting Room & Player ID Cards**: Players now gather in a waiting room and each one shows up as an ID Card with their avatar. The match starts by itself once everyone is **Ready**, and the host can also **Force Start**.
- **Customise Screen Overhaul**: A new tile-grid customiser with category icons, a curated skin palette, and a live preview of your Banner and ID Card. Name and avatar changes now update for everyone in the lobby right away.
- **Options Window**: Tabs for `Graphics`, `Audio`, `Accessibility`, and `About`.
  - **Accessibility**: Card Text Size, Card Hover Delay, and *Confirm Before Disposing a Card*.
  - **Streamer Mode**: Hides IPs and ports, and masks explicit words on your screen only.
  - **About**: In-game EULA, Privacy Policy, NCD/NDA, and dev notes.
- **Adaptive Cards (smarter grammar)**: Sentences now read naturally. The game handles a/an, plurals, subject-verb agreement, possessives, and "the" before country names. Hand cards have a **1 / 2+** pill to switch between singular and plural, and you can right-click cards on the table to toggle them. This stays in sync in multiplayer.
- **Optional Sockets**: Some cards now have optional slots. Fill them for a bigger combo and a higher score, or leave them empty with no penalty. Empty optional slots disappear from the finished sentence.
- **Dealer & RNG Overhaul**:
  - *Quick Hand* has been replaced by a **hand size setting from 12 to 20**. The card mix in your hand scales with it.
  - Hands are better balanced overall, played cards no longer come straight back, and Sticky Notes show up more reliably.
- **Fairer Timeouts**: If time runs out mid-sentence, your unfinished sentence is now submitted as it is, with a −1 point penalty for each empty required slot. You only get a random fallback card if you placed nothing at all.
- **Card Names Updated**:
  - Tape card → **Duct tape piece**
  - Trash card → **Disposal permit**
  - Freeze card → **Freeze coupon**
  - Wild card → **Sticky note**
  - Pointer card → **ID card**
- **Streaks**: The multiplier now caps at **x4** from a 5-win streak (0–1 wins x1, 2 wins x2, 3–4 wins x3, 5+ wins x4).

### Bug Fixes
- Fixed played cards not leaving your hand, or not refilling, in online matches.
- Fixed Freeze coupons:
  - Coupons could be used twice.
  - A new coupon was dealt right after you used one.
  - Coupons could appear in Round 1.
  - The streak badge looked like an active freeze when none was active.
- Fixed "a/an" appearing before proper nouns.
- Fixed the sentence tree cutting off tall sentences. It now scrolls vertically.
- Fixed the Options window and other pop-ups letting clicks through to the screen behind them.
- Deck cleanup: repaired broken prompts, removed duplicate cards, and fixed articles that were built into card text.

---
### Quick Start Instructions
#### Windows
1. Download and extract `TrashTalk-windows.zip` into a folder.
2. Run `TrashTalk.exe`.
#### Linux
1. Download and extract `TrashTalk-linux.zip` into a folder.
2. Make the binary executable and run it:
   ```bash
   chmod +x TrashTalk.x86_64
   ./TrashTalk.x86_64
   ```
#### Multiplayer Connection
- **Host**: Go to **Play**, enter your port (default `42069`), choose your room settings, and open the room. Make sure UDP port 42069 is forwarded on your router, or use a virtual LAN such as Tailscale, ZeroTier, or Radmin.
- **Join**: Go to **Play**, enter the host's IP and port, and connect. Then hit **Ready** in the waiting room.

> ⚠️ **Profiles**: 0.1.4 includes a new Customise system. Avatars saved in 0.1.0 may need to be set up again.

---
### Bug Reports & Feedback
Please report crashes, desyncs, balance feedback, grammar weirdness, and funny card combinations in the private playtest channels or by email: **jugurthasadeg@gmail.com**.
