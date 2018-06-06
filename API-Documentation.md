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

  * **Code:** 200 OK <br />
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

  /schedules

* **Method**

  `GET`
  
* **URL Params**

  **Required:**
 
  `year=[integer]` <br />
  `month=[integer]` <br />
  `week=[integer]` <br />

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:**
    ```javascript
      {
        data: [
          "scheduleId": 2,
          "name": "디자인 패턴 스터디",
          "description": "다양한 디자인 패턴을 공부하고 서로 발표하는 스터디입니다.",
          "leader": "조성빈",
          "decidedAttendance": false,
          "attendMembers": [
            "김태성",
            "마현지",
          ],
          "notAttendMembers": [
            "양정안"
          ],
          "guestMembers": [
            "정소연"
          ],
          "isLeader": true
        ]
      }
    ```
 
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


**스터디 참석 여부 설정**
----
  스터디에 참석할 지, 불참할 지 결정한다.

* **URL**

  /schedules/{scheduleId}/attendance

* **Method**

  `POST`
  
* **URL Params**

  **Required:**
 
  `scheduleId=[integer]`

* **Data Params**

  **Data Type:**

  JSON

  **Required:**
 
  `attendanceCode=[integer]`
  (1: 참석, 3: 불참)

* **Success Response:**

  * **Code:** 200 OK
 
* **Error Response:**

  * **Code:** 401 Unauthorized

  * **Code:** 400 Bad Request <br />
    **Content:**
    ```javascript
      {
        error: {
          "message": "이미 확정된 출석입니다."
        }
      }
    ```

* **Sample Call:**

  ```javascript
    $.ajax({
      url: '/schedule/2/attendance',
      type: 'post',
      data: {
        attendanceCode: 1
      },
      success: function(r) {
        console.log(r);
      }
    });
  ```


**스터디 가입**
----
  스터디에 가입한다.

* **URL**

  /studies/{studyId}/join

* **Method**

  `POST`
  
* **URL Params**

  **Required:**
 
  `studyId=[integer]`

* **Data Params**

  **Data Type:**

   None

* **Success Response:**

  * **Code:** 200 OK
 
* **Error Response:**

  * **Code:** 401 Unauthorized

* **Sample Call:**

  ```javascript
    $.ajax({
      url: '/studies/3/join',
      type: 'post',
      success: function(r) {
        console.log(r);
      }
    });
  ```


**스터디별 주간 출석 현황 조회**
----
  스터디별 주간 출석 현황을 반환한다.

* **URL**

  /schedules/{scheduleId}/attendance

* **Method**

  `GET`
  
* **URL Params**

  **Required:**
 
  `scheduleId=[integer]`
  `year=[integer]`
  `month=[integer]`
  `week=[integer]`

* **Data Params**

  **Data Type:**

   None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:**
    ```javascript
      {
        data: [
          {
            "memberId": 1,
            "memberName": "조성빈",
            "attendanceCode": 1,
            "isGuest": false
          }
        ]
      }
    ```
 
* **Error Response:**

  * **Code:** 401 Unauthorized

* **Sample Call:**

  ```javascript
    $.ajax({
      url: '/schedules/5/attendance',
      type: 'get',
      data: {
        year: 2018,
        month: 5,
        week: 2
      },
      success: function(r) {
        console.log(r);
      }
    });
  ```


**내 정보 조회**
----
  나의 정보와 가입 스터디, 출석 현황을 반환한다.

* **URL**

  /members/{memberId}

* **Method**

  `GET`
  
* **URL Params**

  **Required:**
 
  `memberId=[integer]`

* **Data Params**

  **Data Type:**

   None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:**
    ```javascript
      {
        data: [
          {
            "memberId": 1,
            "joinedStudy": "디자인패턴 스터디",
            "attendedCount": 3,
            "lateCount": 0,
            "notAttendedCount": 1,
            "schedules": [
              {
                "name": "디자인패턴 스터디",
                "startAt": "2018-05-05T05:00:00.000+0000",
                "attendanceCode": 1,
                "isGuest": false
              }
            ],
          }
        ]
      }
    ```
 
* **Error Response:**

  * **Code:** 401 Unauthorized

* **Sample Call:**

  ```javascript
    $.ajax({
      url: '/members/1',
      type: 'get',
      success: function(r) {
        console.log(r);
      }
    });
  ```