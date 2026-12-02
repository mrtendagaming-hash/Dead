# ZOMBIE DOMINION Online Test Backend

## Requirements
- Node.js 20+ and npm

## Start on your computer
```bash
cd server
npm install
# Windows PowerShell: $env:GUEST_SECRET="a-long-random-secret"
# macOS/Linux: export GUEST_SECRET="a-long-random-secret"
npm start
```
Server listens on port 3000. Open the game in a browser and use `http://localhost:3000` on the same computer. For a second phone on the same Wi-Fi, use `http://YOUR_COMPUTER_LAN_IP:3000` and allow port 3000 through the computer firewall.

## Included server endpoints
- Guest ID and signed guest session
- Shared player list
- Create clan / join clan (100-player cap; creator is Leader)
- Server-calculated PvP test battles
- Shared World Boss HP and damage ranking
- One-time server-validated gift-code redemption

## Security / deployment notes
- SQLite persists the test data in `zombie-dominion.sqlite`. Back it up.
- Set a strong `GUEST_SECRET`, `NODE_ENV=production`, HTTPS, and `ALLOWED_ORIGIN` before public deployment.
- The seeded `ZD-START-500K` reward is a TEST SAR balance only, not purchasable or withdrawable value.
- This is an alpha backend, not production-hardened: add verified platform accounts, robust anti-cheat, backups, monitoring, admin tools, matchmaking, clan moderation, event schedules and load testing before public launch.
- The frontend currently connects to server features; local building/troop/research progression remains local and is not yet synchronized to the server.
