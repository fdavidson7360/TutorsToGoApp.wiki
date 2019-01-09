# User Registration
registers new users 

- HTTP request sample
```js
POST /users HTTP/1.1
User-Agent:
Host: www.somewhere.com
Content-Type: application/json

{
  "firstname": "john",
  "lastname": "doe",
  "username": "username",
  "password": "base64encodedpassword",
  "email": "john.doe@tsu.edu",
  "nickname": "jd"
}

```