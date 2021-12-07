`GET /review/{reviewId}` <br>
`POST| /review` <br>
`PUT | /review/{reviewId}` <br>
`DELETE | /review/{reviewId}` <br>
<br>
`GET | /reivew/{sort}` -> `GET | /reivew?sort={type}`

## bookmark
`POST | /nearspot/bookmark`, `POST | /theme/bookmark` -> `POST | /bookmark/{contentId}` 하나로 묶기 <br>
`GET | /theme/bookmark`, `GET | /nearspot/bookmark` -> `GET | /bookmarks?sort={type}`
`GET | /theme/bookmark/{contentId}`, `GET | /nearspot/bookmark/{contentId}` -> `GET | /bookmark/{contentId}`