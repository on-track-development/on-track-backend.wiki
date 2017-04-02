Get a game by game id. A game has a title assigned by the creator of the game. The game id is an identifier assigned by the server. It also have a list of joined players and a creator (createdBy). It is in exactly one of three states:
- started when all players have joined and the game is ongoing
- open when not all players have joined
- finished when a winner has been decided

When the game is over the outcome (win or draw) is indicated and in the case of a win the winner is indicated by the winner attribute.

A game can be joined by connecting to the game socket url indicated by the gameSocketUri attribute, see [join game](https://github.com/on-track-development/on-track-backend/wiki/join-game/) for details. To leave a game, simply disconnect from the socket. 

* **URL**

/games/:gameId

* **Method:**
 
  `GET`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** `{
            gameId: "123456789abc",
            title: "my game",
            joinedPlayers: ["username 1", "username 2"],
            createdBy: "username 1",
            state: "started/open/finished",
            winner: nul,
            outcome: "draw/win"
            gameSocketUri: "TBD"
        }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"status": 401, "message": "could not find game with id weqweqwe", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
