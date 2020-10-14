# API Design

## Endpoints

| Resource | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- |
| `/game/connect` | subscribe to game SSE |   |   |   |
| `/game/play` |    |   |   |   |
| `/game/setup` |    | add player to game {username, password} | update player {status, board} | exit game |
| `/game/assets` | get boards and cards in play |   |   |   |

## Event Listeners

### Setting up a game

**/game/setup**

*   `joined` listener (when client subscribes to setup SSE)
    *   receives player data on players already in the game lobby
*   `playerupdate` listener
    *   receives player data when 1) a new players joins the game lobby or 2) a player "is ready"
*   `gameupdate` listener
    *   receives game metadata
        *   gameStatus (one of: "lobby" or "boardSelection")
        *   playerOrder (order of players for choosing boards)
        *   turnToChoose (player whose turn it is to choose a board)

### Playing a game

**/game/play**

*   `joined` listener (when client subscribes to game SSE)
    *   receives confirmation of connection