# Course Catalog
The course catalog is a protected resource. It can only be accessed after a user logs in and wants to
select or change courses he/she needs help with. It really doesn't have to as all university's catalog is public. However, for our purposes, we've chosen to keep it private.

Because the catalog list can be quite massive, the server __will only process requests that include query parameters specifying the major and the number of courses to retrieve.__ Pagination controls can also be included. Note that courses are implicitly arranged in ascending order and the server __will only return a maximum of 50 courses__ per request. Therefore, if the `count` parameter is not specified, the caller can expect 50 courses or less to be returned.

The API only supports querying for one major at a time. The goal for v2 is to make it handle multiple university major queries at once. Users will generally search for a specific course in the frontend so we can expect this endpoint to be used very sparingly. 

### Examples
#### Get the first 20 computer science courses
- /courses?major=Computer+Science&count=20
#### Starting from the 10th course in the list, get the next 30 courses in the list for Biology majors
- /courses?major=Biology&offset=10&count=30

__NOTE__: All communication is done via SSL/TLS

### HTTP request sample
```js
GET /courses HTTP/1.1
User-Agent: TutorsToGo/v1/iOS/11.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
Host: www.somewhere.com

major=Biology&offset=10&count=3
```

### Success Response
```js
200 OK
Content-Type: application/json; charset=utf-8

[{
     "course_id":   50432,
     "course_name": "BIO 346"
  },
  {
     "course_id":   50433,
     "course_name": "BIO 347"
  },
  {
     "course_id":   50432,
     "course_name": "BIO 401"
  }]
```

### Authorization Error Response
```js
401 Unauthorized
Content-Type: application/json

{
    "error": "You are not authorized to make that request"
}
```

### Could not find Major
```js
404 Not Found
Content-Type: application/json

{
    "error": "Biolory is an invalid major"
}
```

### No Major Specified Error Response
```js
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
    "error": "You must query by major"
}
```