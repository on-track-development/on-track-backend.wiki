Read journey with id journeyid created by the user.

* **URL**

/journeys/:journeyId

* **Method:**
 
  `GET`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** TBD
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{"status": 403, "message": "not allowed to access game with id qweqweqw", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"status": 401, "message": "could not find game with id weqweqwe", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
