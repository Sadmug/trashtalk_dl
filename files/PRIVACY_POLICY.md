# Privacy Policy for TrashTalk

**Effective Date:** November 2026  
**Developer:** Jugurtha (Sadmug) Sadeg  
**Contact:** jugurthasadeg@gmail.com  
**Jurisdiction:** Algeria  

---

> **Plain English Summary:**  
> *TrashTalk* does not spy on you. We have a strict **zero-telemetry** policy: no tracking SDKs, no behavioral surveillance, and no data sales. Multiplayer connects directly between players (Peer-to-Peer), meaning IP addresses are used only in computer memory to keep your match running and are never sent to a master tracking server. Player profiles live solely on your hard drive. During organized playtests, the developer may record gameplay for bug fixing and promotional trailers.

---

### 1. Strict Zero-Telemetry Architecture
*TrashTalk* is built around digital privacy and local software independence:
- **No Analytics SDKs:** The game client contains zero telemetry libraries, crash reporting trackers (e.g., Sentry, Unity Analytics, Google Analytics), or behavioral monitoring tools.
- **No Usage Harvesting:** We do not track how long you play, which cards you pick, your win/loss statistics, or your hardware specs.
- **No Third-Party Brokers:** We never harvest, broker, share, or sell personal data.

### 2. Peer-to-Peer (P2P) Multiplayer & IP Addresses
*TrashTalk* utilizes a direct **Peer-to-Peer (P2P)** networking model rather than centralized relay servers:
- **Direct Connection:** When you host or join a game lobby via Direct IP, a direct socket connection is established between your computer and the host's machine.
- **In-Memory Networking Only:** To route game state packets (card plays, sentence completions, votes), your public IP address and chosen in-game display name are held **strictly in volatile memory (RAM)** by the participating computers for the duration of the match.
- **No Central Logging:** Jugurtha (Sadmug) Sadeg does not host a centralized database logging session histories, IP addresses, or multiplayer traffic. When a game session closes, the network connection terminates completely.

*Security Notice:* As with any classic Direct IP multiplayer game, joining a host exposes your IP address to that host and connected peers. We advise playing with friends you trust or using a Virtual Private Network (VPN) if you wish to mask your network location.

### 3. Organized Playtest Session Recordings
To facilitate development, balance evaluation, and promotional material during the Pre-Alpha:
- **Developer Recordings:** During scheduled playtest sessions organized by the Developer, the Developer may record the screen, in-game actions, text chat, player nicknames, and associated Discord/voice channels.
- **Purpose:** These recordings are used solely to analyze UI/UX clarity, diagnose desynchronization bugs, evaluate card balance, and produce game trailers or social media updates.
- **Player Choice:** If you do not wish your voice or real-time gameplay to be captured in promotional materials, you may participate using private peer lobbies, adjust your display name to a generic handle, or mute your microphone during recorded sessions.

### 4. Local File Storage Only
All player configurations, custom cosmetics, and options are stored locally on your own computer:
- **Storage Path:** Save data is written locally (e.g., `user://profile.json` or your platform's application data folder: `%APPDATA%/TrashTalk` on Windows or `~/.local/share/TrashTalk` on Linux).
- **Player Sovereignty:** This file is completely under your control. You may inspect, modify, or erase it at any time. We keep no cloud backups or remote copies.

### 5. Voluntary Direct Inquiries
If you reach out directly via email (`jugurthasadeg@gmail.com`) or our community channels with bug reports or questions:
- Your contact information is used strictly to communicate with you regarding your inquiry.
- We will never subscribe you to marketing emails or newsletters without your explicit consent.

### 6. Children's Privacy
Because *TrashTalk* does not collect, retain, or transmit personal data to an external server, our software does not knowingly harvest personal information from children under 13 (or under 16 in the European Economic Area).

### 7. Contact & Data Subject Rights
For any questions regarding this Privacy Policy or our software architecture, contact:  
**Jugurtha (Sadmug) Sadeg**  
Email: **jugurthasadeg@gmail.com**
