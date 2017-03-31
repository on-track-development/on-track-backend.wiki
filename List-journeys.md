**List journeys**
----
List journeys created by the user.

* **URL**

/journeys

* **Method:**

`GET`
  
* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** ```
     [
         {
             "createdBy": "testuser",
             "journeyId": "123456789abc"
         },
         {
             "createdBy": "testuser",
             "journeyId": "cba987654321"
         }
     ]```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`
