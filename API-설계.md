### POST `/signin`
- 로그인 <br>

Request

```
{
    "username": "testuser", // required
    "password": "test123"   // required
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
    "username": "newuser", // required
    "password": "new123"   // required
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
    "username": "testuser" // required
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

***

### POST `/profile`
- 프로필 설정
- 로그인 필요 <br>

Request

`content-type: form-data`
```
nickname: "nickname" // required X
profileImgUrl: file  // required X
```

Response

```
200 OK
```
```
{
    "createdAt": "2021-12-08T15:15:25.399",
    "modifiedAt": "2021-12-08T21:36:40.149",
    "id": 1,
    "username": "testuser",
    "nickname": "hello",
    "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
}
```
