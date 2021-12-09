### GET `/themes`
- 테마별 인기 여행지 요청 <br>

Request X

Response

```
200 OK
```
```
{
 "cat2": "C0112",
 "cat3": "C01120001",
 "cat1": "C01",
 "trip_theme": "가족",
 "popular_list": [
        {
            "readcount": 26559,
            "contentid": 1904557,
            "firstimage2": "http://tong.visitkorea.or.kr/cms/resource/33/1185433_image3_1.jpg",
            "title": "강릉 경포로 떠나는 누정 시·문학 기행",
            "areacode": 32,
            "createdtime": 20140311131403,
            "mapy": 37.7865588677,
            "contenttypeid": 25,
            "mapx": 128.8850778068,
            "cat2": "C0112",
            "cat3": "C01120001",
            "modifiedtime": 20210901094738,
            "cat1": "C01",
            "mlevel": 6,
            "sigungucode": 1,
            "firstimage": "http://tong.visitkorea.or.kr/cms/resource/33/1185433_image2_1.jpg"
        },
        {
            "readcount": 20408,
            "contentid": 1869491,
            "firstimage2": "http://tong.visitkorea.or.kr/cms/resource/70/1589970_image3_1.jpg",
            "title": "바오밥나무 아래서 어린왕자 만나볼까?",
            "areacode": 31,
            "createdtime": 20131210163619,
            "mapy": 37.0951998733,
            "contenttypeid": 25,
            "mapx": 127.4063399677,
            "cat2": "C0112",
            "cat3": "C01120001",
            "modifiedtime": 20210604164144,
            "cat1": "C01",
            "mlevel": 6,
            "sigungucode": 23,
            "firstimage": "http://tong.visitkorea.or.kr/cms/resource/70/1589970_image2_1.jpg"
        }, 
}
```

***

### POST `/themes`
- 테마별 인기 여행지 리스트 필터 <br>

Request

```
{
    "quantity" : "2",
    "cat1": "C01",
    "cat2": "C0112",
    "cat3": "C01120001"
}
```

Response

```
200 OK
```
```
{
  "readcount": 26559,
  "contentid": 1904557,
  "firstimage2": "http://tong.visitkorea.or.kr/cms/resource/33/1185433_image3_1.jpg",
  "title": "강릉 경포로 떠나는 누정 시·문학 기행",
  "areacode": 32,
  "createdtime": 20140311131403,
  "mapy": 37.7865588677,
  "contenttypeid": 25,
  "mapx": 128.8850778068,
  "cat2": "C0112",
  "cat3": "C01120001",
  "modifiedtime": 20210901094738,
  "cat1": "C01",
  "mlevel": 6,
  "sigungucode": 1,
  "firstimage": "http://tong.visitkorea.or.kr/cms/resource/33/1185433_image2_1.jpg"
}
```

***

### GET `/themes/{contentId}`
- 테마별 인기 여행지 상세데이터 조회 <br>

Request X

Response

```
200 OK
```
```
{
    "overview": "강원도 삼척은 하나의 거대한 천연동굴밭이다. 대이리 동굴지대에서만 10여개의 크고 작은 석회암 동굴이 발견됐는데 그중에는 동양 최대 규모를 자랑하는 유명 동굴, 환선굴도 있다. 웅장하고 기이한 동굴 내부를 구경하다 보면 어느새 무더위는 사라지고 경외감만 남는다. 세계 유명 동굴과 그 생태 등을 재현한 동굴신비관 역시 빼놓을 수 없는 구경거리다. 동굴탐험을 마치면 천혜의 풍광을 자랑하는 삼척의 해변과 산림도 느껴보자.",
    "contentid": 2401954,
    "firstimage2": "http://tong.visitkorea.or.kr/cms/resource/40/2037140_image3_1.jpg",
    "title": "“동굴아, 여름을 부탁해”...그늘 찾아 떠나는 삼척여행",
    "areacode": 32,
    "createdtime": 20160818092253,
    "mapy": 37.3259535342,
    "contenttypeid": 25,
    "mapx": 129.0205714417,
    "cat2": "C0114",
    "cat3": "C01140001",
    "modifiedtime": 20160927182815,
    "cat1": "C01",
    "mlevel": 6,
    "sigungucode": 4,
    "firstimage": "http://tong.visitkorea.or.kr/cms/resource/40/2037140_image2_1.jpg"
}
```

***

### POST `/themes/{contentId}/bookmark`
- 테마별 인기 여행지 즐겨찾기 <br>

Request

```
{
    "title": "즐겨찾기한 제목",
    "img_url": "즐겨찾기한 이미지 url"
}
```

Response

```
200 OK
```

***
### DELETE `/themes/{contentId}/bookmark`
- 테마별 인기 여행지 즐겨찾기 해제 <br>

Request X

Response

```
200 OK
```

***
### GET `/themes/{contentId}/bookmark`
- 테마별 인기 여행지 즐겨찾기 여부 확인 <br>

Request X

Response

```
200 OK
```
```
{
    "bookmarkStatus": true
}
```

***