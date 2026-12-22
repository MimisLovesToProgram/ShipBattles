# Ship Battles

A turn-based 3D naval strategy game built with **Unity** and **C#**. Command a fleet, capture islands, earn coins and take down your opponent. I made it when I was 13 (so don't expect fancy graphics haha).

![Main menu](screenshots/Screenshot__47_.png)

## Game Modes

- **Player vs Player:** two players take turns.
- **Training (Player vs AI):** play against the computer.

After choosing a mode, pick a map size: **8x8**, **9x9** or **10x10**. Each size allows a specific fleet. On the 10x10 map you get 2 Normal, 2 Speedy, 1 Armed and 1 Tough ship.

## How to Win

- Reach the enemy's harbour, **or**
- Destroy the enemy's fleet.

A player can also surrender once all ships are deployed, which gives the opponent the win.

## Setting Up

Select one of your harbours with the highlighter and choose which ship to deploy there. In a two-player game, the second player deploys after the first.

The **random deploy** button places all of your remaining ships at once. In Training, it is also the way to deploy the AI's ships.

![Ship deployment](screenshots/Screenshot__50_.png)

## Your Turn

Select a ship to see its stats, then **Move** or **Attack**. Press **X** to choose a different ship. Each turn is timed, and if the timer reaches 0 you lose the turn.

### Movement

Blue tiles show where the ship can go. Ships cannot pass through islands or other ships, or leave the map. Speedy Ships can move twice per turn.

![Movement](screenshots/Screenshot__54_.png)

### Combat

Red tiles show attack range. Pick a tile with an enemy ship to fire a cannonball.

- Damage is close to the ship's average damage at short range and drops with distance.
- Cannonballs cannot go over islands.
- A ship that runs out of health sinks.

![Attack range](screenshots/Screenshot__55_.png)

## Ships

| Ship | Health | Avg. damage | Moves per turn | Range | Price (coins) |
|---|---|---|---|---|---|
| Normal | 150 | 150 | 1 | 3 | 45 |
| Speedy | 100 | 150 | 2 | 2 | 55 |
| Armed | 200 | 300 | 1 | 4 | 90 |
| Tough | 300 | 200 | 1 | 3 | 85 |

## Islands and Coins

- Move a ship next to an island to capture it. Grey islands are neutral.
- Each turn, you earn one coin for every island you own.
- An enemy ship can steal your island unless one of your ships is guarding it.
- If your last guard leaves while an enemy is there, the enemy takes the island immediately.

![Islands and flags](screenshots/Screenshot__56_.png)

## Buying Ships

Once one of your ships has sunk, you can spend coins to replace it. Select one of your harbours and choose a ship. The AI follows the same rule.

![Ship shop](screenshots/Screenshot__57_.png)

## Healing and Health

- A damaged ship that returns to a harbour slowly regains health.
- If it is hit while healing, healing pauses.
- The heart button shows the health of every ship, including enemy ships.

## Want to Play?

The "Play The Game" folder includes one APK file for playing on Android* and a .zip folder for the Windows game.

**The game was originally designed for computers, there may be a couple of issues with the Android version.*
