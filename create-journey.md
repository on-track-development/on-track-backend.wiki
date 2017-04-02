Journey object represent on-track journeys and contains destination, clues and questions among other things. A journey id is created by the server to uniquely identify the journey. It also adds the createdBy datafield which contains the username of its creator. 

* **URL**

/journeys

* **Method:**

`POST`
  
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
