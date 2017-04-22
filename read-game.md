Get a game by game id. The game id is an identifier assigned by the server. It also have a list of joined players. It is in exactly one of three states:
- started when all players have joined
- open when not all players have joined
- finished when a winner has been decided

When the game is over the outcome (win or draw) is indicated and in the case of a win the winner is indicated by the winner attribute.

A game can be joined, see [join game](https://github.com/on-track-development/on-track-backend/wiki/join-game/) for details. To leave a game, see [leave game](https://github.com/on-track-development/on-track-backend/wiki/leave-game/). 

* **URL**

/games/:gameId

* **Method:**
 
  `GET`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** ```json 
      {
            "gameId": "123456789abc",
            "journeyTitle": "duckburg"
            "joinedPlayers": ["username 1", "username 2"],
            "state": "started/open/finished",
            "winner": nul,
            "outcome": "nul/draw/win"
            "score": {
                 "username 1": 0,
                 "username 2": 0
            }
       }```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"status": 401, "message": "could not find game with id weqweqwe", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
