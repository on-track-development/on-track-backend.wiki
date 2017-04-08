Deletes journey with id journeyid. The journey to be deleted must be created by the deleting user. 

* **URL**
/journeys/:journeyid

* **Method:**
`DELETE`
  
* **Success Response:**

  * **Code:** 200 <br />
    **Content:** see [read journey](https://github.com/on-track-development/on-track-backend/wiki/read-journey)
 
* **Error Response:**
  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{"status": 403, "message": "not your game", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"status": 401, "message": "could not find game with id weqweqwe", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
