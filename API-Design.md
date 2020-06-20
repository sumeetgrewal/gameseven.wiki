# API Design

## Endpoints

| Resource | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- |
| `/game` | subscribe to SSE |   |   |   |
| `/game/player` |   | add player to game {username, password} | update player {status, board} | exit game |

## Event Listeners

### Starting a game

*   Listen when players join the lobby or when players are ready
*   Listen when server starts the game

### Choosing boards

*   Listen for when it's your turn to choose a board
*   Listen for boards other players have chosen
*   Listen for the card reveal