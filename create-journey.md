**Create journey**
----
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
         "<journeyid>": {
             "createdBy": "<username>"
         }
    }```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Email Invalid" }`
