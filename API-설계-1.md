### GET `/nearspots?lat={lat}&lng={lng}`
- 내 위치 좌표 요청 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***

### POST `/nearspots`
- 근처 여행지 리스트 필터 <br>

Request

```
{


}
```

Response

```
200 OK
```
```
{
  
}
```

***

### GET `/nearspots/{contentId}`
- 근처 여행지 상세데이터 조회 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***

### POST `/nearspots/{contentId}/bookmark`
- 근처 여행지 즐겨찾기 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***
### DELETE `/nearspots/{contentId}/bookmark`
- 근처 여행지 즐겨찾기 해제 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***

### GET `/nearspots/{contentId}/bookmark`
- 근처 여행지 즐겨찾기 여부 확인 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***

### GET `/themes`
- 테마별 인기 여행지 요청 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***

### POST `/themes`
- 테마별 인기 여행지 리스트 필터 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***

### GET `/themes/{contentId}`
- 테마별 인기 여행지 상세데이터 조회 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***

### POST `/themes/{contentId}/bookmark`
- 테마별 인기 여행지 즐겨찾기 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***
### DELETE `/themes/{contentId}/bookmark`
- 테마별 인기 여행지 즐겨찾기 해제 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***
### GET `/themes/{contentId}/bookmark`
- 테마별 인기 여행지 즐겨찾기 여부 확인 <br>

Request

```
{
   
}
```

Response

```
200 OK
```
```
{
    
}
```

***