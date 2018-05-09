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
    **Header:** `Authorization: Bearer <token>`
 
* **Error Response:**

  * **Code:** 401 Unauthorized

* **Sample Call:**

  ```javascript
    $.ajax({
      url: '/login',
      type: 'post',
      data: {
        username: '010-0000-0000'
      },
      dataType: 'json',
      success: function(r) {
        console.log(r);
      }
    });
  ```


**스터디 목록 조회**
----
  스터디 목록과 해당 스터디의 출석 목록을 반환한다.

* **URL**

  /schedule

* **Method**

  `GET`
  
*  **URL Params**

  **Required:**
 
  `year=[integer]` <br />
  `month=[integer]` <br />
  `week=[integer]` <br />

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ <br />
      data: [ <br />
        "scheduleId": 2, <br />
        "name": "디자인 패턴 스터디", <br />
        "description": "다양한 디자인 패턴을 공부하고 서로 발표하는 스터디입니다.", <br />
        "leader": "조성빈", <br />
        "attendMembers": [ <br />
          "김태성", <br />
          "마현지", <br />
          "정소연" <br />
        ], <br />
        "notAttendMembers": [ <br />
          "양정안" <br />
        ] <br />
      ] <br />
    }`
 
* **Error Response:**

  * **Code:** 401 Unauthorized

* **Sample Call:**

  ```javascript
    $.ajax({
      url: '/schedule',
      type: 'get',
      data: {
        year: 2018,
        month: 5,
        week: 1
      },
      success: function(r) {
        console.log(r);
      }
    });
  ```