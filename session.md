**session**
----
Fetches session information, such as username and authentication status. 

* **URL**
/session

* **Method:**
`GET`
  
*  **URL Params**
None

* **Data Params**
None

* **Success Response:**
  * **Code:** 200 <br />
    **Content:** `{ username : "pelle", logged_in: true }` if logged in, `{ username : nul, logged_in: false }` otherwise.
 
* **Error Response:**
None

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 