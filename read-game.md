Get list of all games. 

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
    **Content:** `{ error : "Log in" }`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Log in" }`
