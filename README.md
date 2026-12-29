# Roblox Dev Hub

## Strength station

Train at a cyan pad to gain one Strength point per rep. The server checks distance and enforces a separate one-second cooldown for each player. Scores last until the player leaves.

### Try it in Roblox Studio

1. Open a fresh Baseplate and add a Script to ServerScriptService.
2. Replace its contents with [TrainingStation.server.luau](TrainingStation.server.luau) and press Play.
3. Walk to the cyan pad near spawn. Hold the Train prompt for half a second and check Strength on the leaderboard.

### Multiplayer check

Start a local server with two players. Train with one player and check that only their score changes. Try training with both at once, then move away and check that the prompt disappears.

Adjust GAIN and COOLDOWN in the script to tune progression. Use a separate test place if your game already manages a Strength stat.
