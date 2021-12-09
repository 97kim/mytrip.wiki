### GET `/nearspots?lat={lat}&lng={lng}`
- 위치 기반 근처 여행지 조회 <br>

Request X

Response

```
200 OK
```
```
[
    {
        "readcount": 23225,
        "addr1": "서울특별시 종로구 궁정동 55-5",
        "contentid": 1603543,
        "dist": 229,
        "booktour": 0,
        "firstimage2": "http://tong.visitkorea.or.kr/cms/resource/69/1568069_image3_1.jpg",
        "title": "무궁화동산",
        "areacode": 1,
        "createdtime": 20120416153015,
        "mapy": 37.5843076223,
        "contenttypeid": 12,
        "mapx": 126.9721572068,
        "cat2": "A0202",
        "cat3": "A02020700",
        "modifiedtime": 20210330154829,
        "cat1": "A02",
        "mlevel": 6,
        "sigungucode": 23,
        "firstimage": "http://tong.visitkorea.or.kr/cms/resource/69/1568069_image2_1.jpg"
    },
    ... 
]
```

***

### POST `/nearspots`
- 위치 기반 근처 여행지 필터 적용<br>

Request

```
{
    "lat_give": "37.58549382575489",  // required
    "lng_give": "126.97004739512613", // required
    "type_give": "trip",              // required (trip, food, accommodation, festival)
    "quantity_give": "15"             // required (15, 20, 25, 30)
}
```

Response

```
200 OK
```
```
[
    {
        "readcount": 23225,
        "addr1": "서울특별시 종로구 궁정동 55-5",
        "contentid": 1603543,
        "dist": 229,
        "booktour": 0,
        "firstimage2": "http://tong.visitkorea.or.kr/cms/resource/69/1568069_image3_1.jpg",
        "title": "무궁화동산",
        "areacode": 1,
        "createdtime": 20120416153015,
        "mapy": 37.5843076223,
        "contenttypeid": 12,
        "mapx": 126.9721572068,
        "cat2": "A0202",
        "cat3": "A02020700",
        "modifiedtime": 20210330154829,
        "cat1": "A02",
        "mlevel": 6,
        "sigungucode": 23,
        "firstimage": "http://tong.visitkorea.or.kr/cms/resource/69/1568069_image2_1.jpg"
    },
    ...
]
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