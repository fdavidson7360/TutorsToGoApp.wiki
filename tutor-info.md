# Tutor Details
Gets information for a tutor

__NOTE__: All communication is done via SSL/TLS and __you must be authorized to use this endpoint__

### HTTP request sample
```js
GET /tutors/{tutor_id} HTTP/1.1
User-Agent: TutorsToGo/v1/iOS/11.1
Host: www.somewhere.com
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c       
```

### Success Response
```js
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "id": "Xydstdsydus89890aas",
    "pic": "https://www.amazon.com/s3/pic.jpg",
    "username": "johncanteach88",
    "promo_message": "I'm very passionate about teaching Mathematics",
    "rating": 5,
    "num_user_ratings": 224,
    "links": [
      "self": "https://api.tutorstogo.com/v1/tutor/Xydstdsydus89890aas"
    ]
}  
```

### Error Response
```js
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
    "error": "Invalid tutor id",
}
```
