# Courses user needs help with
allows an authenticated user to create or update list of courses he/she needs tutoring in.
The backend is passed a list of CRNs (course registration number) which uniquely
identifies each course in the school's catalog. I believe it's usually a 5 digit number

__NOTE__: All communication is done via SSL/TLS

### HTTP request sample
```js
POST /users/{user_id}/courses/sos HTTP/1.1
User-Agent: TutorsToGo/v1/iOS/11.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
Host: www.somewhere.com
Content-Type: application/json

[
    20235,
    20456,
    30045,
    23456
]
```

### Success Response
```js
200 OK
Content-Type: application/json; charset=utf-8

{
    "goto_url": "/users/{user_id}"
}
```

### Authorization Error Response
```js
401 Unauthorized
Content-Type: application/json

{
    "error": "You are not authorized to make that request"
}
```

### Data Error Response
```js
400 Bad Request
Content-Type: application/json

{
    "error": "Invalid CRN numbers",
    "CRNs": [
        11123,
        20345,
        45098
    ]
}
```
