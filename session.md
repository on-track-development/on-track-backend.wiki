**session**
----
Fetches session information, such as username and authentication status. 

* **URL**
/session

* **Method:**
`GET`

* **Success Response:**
  * **Code:** 200 <br />
    **Content:** `{ username : "pelle", logged_in: true }` if logged in, `{ username : nul, logged_in: false }` otherwise.
 
* **Error Response:**
None
