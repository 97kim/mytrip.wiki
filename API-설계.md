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
    "username": "newuser",
    "password": "new123"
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

### POST `/signup/check`
- 회원가입 시 아이디 유효성 검사 <br>

Request

```
{
    "username": "testuser"
}
```

Response
```
200 OK
```
```
{
    "exists": true // or false
}
```

