**login**
----
Mock login API... always succeeds with the provided username! 

* **URL**
/session

* **Method:**
`POST`

* **Data Params**

   **Required:**

   username=[string]

* **Success Response:**
  * **Code:** 200 <br />
    **Content:** same as for [GET /session](https://github.com/on-track-development/on-track-backend/wiki/session)
 
* **Error Response:**

    Code: 400 Bad Request
    Content: "keyerror: <missing key>"
