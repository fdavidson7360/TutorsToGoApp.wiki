# Courses user needs help with
allows an authenticated user to pick a list of courses he/she needs tutoring in

__NOTE__: All communication is done via SSL/TLS

- HTTP request sample
```js
POST /users/{user_id}/courses/sos HTTP/1.1
User-Agent: TutorsToGo/v1/iOS/11.1
Host: www.somewhere.com
Content-Type: application/json

{
    [

}
```

- Success Response
```js
200 OK
Content-Type: application/json; charset=utf-8
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

{
    "goto_url": "/user/{user_id}/current_courses"
}
```

- Error Response
```js
400 Bad Request
Content-Type: application/json

{
    "errors": [
        "Username already taken",
        "Password has to be more than 8 characters long",
        "Email is invalid"
    ]
}
```
