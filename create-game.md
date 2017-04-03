Game object represent open on-track games that can be joined by players. See [read game](https://github.com/on-track-development/on-track-backend/wiki/read-game) for details on what the game objects look like. A player can only create one game at a time. 

* **URL**

/games

* **Method:**

`POST`
  
* **Data Params**

   **Required:**

   **Optional:**

   `title=[string] title of game used for display purposes (if none is provided, the game id is used)`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** same as for [read game](https://github.com/on-track-development/on-track-backend/wiki/read-game)

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"status": 400, "message": "could not create game because reasons", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{"status": 403, "message": "can only have one open game", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
