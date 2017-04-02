Get a game by game id.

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
            gameSocketUri: "TBD"
        }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"status": 401, "message": "could not find game with id weqweqwe", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
