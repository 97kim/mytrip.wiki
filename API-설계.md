### POST `/signin`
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
    "username": "testuser"
}
```

***

