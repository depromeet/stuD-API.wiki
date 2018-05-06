**로그인**
----
  로그인한 계정 정보를 담고 있는 JWT 토큰을 반환한다.

* **URL**

  /login

* **Method**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Data Type:**

  JSON

  **Required:**
 
  `username=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Header:** `Authorization: <token>`
 
* **Error Response:**

  * **Code:** 401 Unauthorized

* **Sample Call:**

  ```javascript
    $.ajax({
      url: '/login',
      data: {
        username: '010-0000-0000'
      },
      dataType: 'json',
      type: 'post',
      success: function(r) {
        console.log(r);
      }
    });
  ```