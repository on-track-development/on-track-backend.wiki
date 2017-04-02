A journey object can be modified by its creator by using the unique identifier of the journey. 

* **URL**

/journeys/:journeyid

* **Method:**

`PATCH`
  
* **Data Params**

   **Required:**
    TBD
   `id=[integer]`

   **Optional:**
    TBD
   `photo_id=[alphanumeric]`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** ```json 
    {
        "createdBy": "testuser",
        "journeyId": "123456789abc"
    }```
 
* **Error Response:**


  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"status": 400, "message": "could not create journey because reasons", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"status": 401, "message": "Not logged in", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 403 UNAUTHORIZED <br />
    **Content:** `{"status": 403, "message": "you can only modify your own journeys", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"status": 404, "message": "could not modify journey with id 123123ddd", "traceback": nul, "cpVersion": "10.2.1", "appVersion": "0"}`
