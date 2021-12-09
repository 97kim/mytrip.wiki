## 📌 ERD
![QuickDBD-export](https://user-images.githubusercontent.com/64389162/145237600-772b0fa5-4db9-4c96-8db6-00626da38006.png)

***

## 📌 API 설계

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

***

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

### GET `/reviews?sort={sort}`
- 리뷰 리스트 조회 <br>

Request
`X`

Response
```
200 OK
```
```
[
    {
        "createdAt": "2021-12-08T19:54:22.337",
        "modifiedAt": "2021-12-08T22:02:30.638",
        "id": 15,
        "title": "아침 공기 좋네요",
        "place": "지리산",
        "review": "아침부터 등산하니 좋다!",
        "reviewImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/reviewImg/1aa44564-7a26-402b-97c6-ae0de0f625e2testimg.jpeg",
        "likeCnt": 1,
        "user": {
            "createdAt": "2021-12-08T15:15:25.399",
            "modifiedAt": "2021-12-08T21:36:40.149",
            "id": 1,
            "username": "testuser",
            "nickname": "hello",
            "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
        },
        "comments": [],
        "userReviewLikes": [
            {
                "createdAt": "2021-12-08T22:02:30.615",
                "modifiedAt": "2021-12-08T22:02:30.615",
                "id": 18
            }
        ]
    },
    ...
]
```

***

### POST `/review`
- 리뷰 생성
- 로그인 필요 <br>

Request

`content-type: form-data`
```
review_data: {
                  "title": "test2",
                  "place": "test2",
                  "review": "test2"
              } // required, Blob(application/json)
review_img: file // required X, multipart/form-data
```

Response

```
200 OK
```
```
{
    "createdAt": "2021-12-08T22:27:04.641",
    "modifiedAt": "2021-12-08T22:27:04.641",
    "id": 25,
    "title": "여행을 떠나요",
    "place": "여수",
    "review": "여수밤바다 들으며 갑시다",
    "reviewImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/reviewImg/3786c7f2-9bed-4966-b0c9-573261270f53ERD.png",
    "likeCnt": 0,
    "user": {
        "createdAt": "2021-12-08T15:15:25.399",
        "modifiedAt": "2021-12-08T21:36:40.149",
        "id": 1,
        "username": "testuser",
        "nickname": "hello",
        "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
    },
    "comments": null,
    "userReviewLikes": null
}
```

***

### PUT `/reviews/{reviewId}`
- 리뷰 수정
- 로그인 필요 <br>

Request

`content-type: form-data`
```
review_data: {
                  "title": "test2",
                  "place": "test2",
                  "review": "test2"
              } // required, Blob(application/json)
review_img: file // required X, multipart/form-data
```

Response

```
200 OK
```
```
{
    "createdAt": "2021-12-08T22:39:35.664",
    "modifiedAt": "2021-12-08T22:43:14.302",
    "id": 27,
    "title": "수정된 제목",
    "place": "수정된 장소",
    "review": "수정된 내용",
    "reviewImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/reviewImg/a62d26c6-b2b6-4442-a108-5a6f92695c62testimg.jpeg",
    "likeCnt": 0,
    "user": {
        "createdAt": "2021-12-08T15:15:25.399",
        "modifiedAt": "2021-12-08T21:36:40.149",
        "id": 1,
        "username": "testuser",
        "nickname": "hello",
        "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
    },
    "comments": [],
    "userReviewLikes": []
}
```

***

### GET `/reviews/{reviewId}`
- 리뷰 조회

Request
`X`

Response

```
200 OK
```
```
{
    "createdAt": "2021-12-08T22:39:35.664",
    "modifiedAt": "2021-12-08T22:43:14.302",
    "id": 27,
    "title": "수정된 제목",
    "place": "수정된 장소",
    "review": "수정된 내용",
    "reviewImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/reviewImg/a62d26c6-b2b6-4442-a108-5a6f92695c62testimg.jpeg",
    "likeCnt": 0,
    "user": {
        "createdAt": "2021-12-08T15:15:25.399",
        "modifiedAt": "2021-12-08T21:36:40.149",
        "id": 1,
        "username": "testuser",
        "nickname": "hello",
        "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
    },
    "comments": [],
    "userReviewLikes": []
}
```

***

### DELETE `/reviews/{reviewId}`
- 리뷰 삭제
- 로그인 필요

Request `X`

Response
```
200 OK
```

***

### GET `/reviews/{reviewId}/like`
- 좋아요 상태 체크
- 로그인 필요

Request `X`

Response

```
200 OK
```
```
{
    "likeStatus": false // or true
}
```

***

### POST `/reviews/{reviewId}/like`
- 좋아요
- 로그인 필요

Request `X`

Response

```
200 OK
```

***

### DELETE `/reviews/{reviewId}/like`
- 좋아요 해제
- 로그인 필요

Request `X`

Response

```
200 OK
```

***
### GET `/reviews/{reviewId}/comments`
- 댓글 조회

Request `X`

Response

```
200 OK
```
```
[
    {
        "createdAt": "2021-12-08T23:29:17.176",
        "modifiedAt": "2021-12-08T23:29:17.176",
        "id": 42,
        "comment": "무플 방지",
        "user": {
            "createdAt": "2021-12-08T15:15:25.399",
            "modifiedAt": "2021-12-08T21:36:40.149",
            "id": 1,
            "username": "testuser",
            "nickname": "hello",
            "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
        }
    },
    ...
]
```

***

### POST `/reviews/{reviewId}/comment`
- 댓글 생성
- 로그인 필요

Request

```
{
    "comment": "댓글 달아보자" // required
}
```

Response
```
200 OK
```
```
{
    "createdAt": "2021-12-08T23:37:53.095",
    "modifiedAt": "2021-12-08T23:37:53.095",
    "id": 44,
    "comment": "댓글 달아보자",
    "user": {
        "createdAt": "2021-12-08T15:15:25.399",
        "modifiedAt": "2021-12-08T21:36:40.149",
        "id": 1,
        "username": "testuser",
        "nickname": "hello",
        "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
    }
}
```

***

### PUT `/reviews/{reviewId}/comments/{commentId}`
- 댓글 수정
- 로그인 필요

Request

```
{
    "comment": "댓글 수정해보자" // required
}
```

Response
```
200 OK
```
```
{
    "createdAt": "2021-12-08T23:37:53.095",
    "modifiedAt": "2021-12-09T00:08:37.562",
    "id": 44,
    "comment": "댓글 수정해보자",
    "user": {
        "createdAt": "2021-12-08T15:15:25.399",
        "modifiedAt": "2021-12-08T21:36:40.149",
        "id": 1,
        "username": "testuser",
        "nickname": "hello",
        "profileImgUrl": "https://dk9q1cr2zzfmc.cloudfront.net/profile/807657cf-126e-4253-a39d-192aff1b9744default.jpg"
    }
}
```

***

### DELETE `/reviews/{reviewId}/comment/{commentId}`
- 댓글 삭제
- 로그인 필요

Request `X`

Response

```
200 OK
```

***

### 401 Error
```
{
    "timestamp": "2021-12-08T15:38:39.979+00:00",
    "status": 401,
    "error": "Unauthorized",
    "path": "/reviews/38/comments/44"
}
```