### POST `/signin`
- 로그인 <br>

Request

```
{
    "username": "testuser", // string
    "password": "test123"   // string
}
```

Response
```
200 OK
```
```
{
    "token": "HEADER.PAYLOAD.VERIFY SIGNATURE",
    "username": "testuser"
}
```

***

### POST `/signup`
- 회원가입 <br>

Request

```
{
    "username": "newuser", // string
    "password": "new123"   // string
}
```
Response
```
200 OK
```
```
{
    "token": "HEADER.PAYLOAD.VERIFY SIGNATURE",
    "username": "newuser"
}
```

***

