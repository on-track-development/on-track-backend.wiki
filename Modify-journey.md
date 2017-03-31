**Modify journey**
----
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
         "<journeyid>": {
             "createdBy": "<username>"
         }
    }```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Email Invalid" }`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  * **Code:** 403 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Email Invalid" }`
