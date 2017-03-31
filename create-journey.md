**Create journey**
----
Journey object represent on-track journeys and contains destination, clues and questions among other things. 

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
    **Content:** `journeyid: {
         createdBy: <username>,
         TBD
    }`
 
* **Error Response:**

  <_Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be._>

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Email Invalid" }`
