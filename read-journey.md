Get journey created by the user by journey id.

* **URL**

/journeys/:journeyid

* **Method:**

`GET`
  
* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** ```
     {
         "createdBy": "testuser",
         "journeyId": "123456789abc"
     }```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

