Deletes game with id gameid. Games to be deleted must be created by the deleting user and not ongoing. 

* **URL**
/game/:gameid

* **Method:**
`DELETE`
  
* **Success Response:**

  * **Code:** 200 <br />
    **Content:** see [read game](https://github.com/on-track-development/on-track-backend/wiki/read-journey)
 
* **Error Response:**
  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{"status": 401, "message": "Cannot be removed (ongoing)", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{"status": 401, "message": "Cannot be removed (not created by you)", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"status": 401, "message": "could not find game with id weqweqwe", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
