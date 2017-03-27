**login**
----
Mock login API... always succeeds with the provided username!

* **URL**
/session/login

* **Method:**
`POST`
  
*  **URL Params**
None

* **Data Params**

   **Required:**

   username=[string]

* **Success Response:**
  * **Code:** 200 <br />
    **Content:** same as for [GET /session](https://github.com/on-track-development/on-track-backend/wiki/session)
 
* **Error Response:**

    Code: 400 Bad Request
    Content: "keyerror: <missing key>"


* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 