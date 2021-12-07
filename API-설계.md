`GET /review/{reviewId}` <br>
`POST| /review` <br>
`PUT | /review/{reviewId}` <br>
`DELETE | /review/{reviewId}` <br>
<br>
`GET | /reivew/{sort}` -> `GET | /reivew?sort={type}`

## bookmark
`POST | /nearspot/bookmark`, `POST | /theme/bookmark` -> `POST | nearspots/{contentId}/bookmark`, `POST | themes/{contentId}/bookmark` <br>
`GET | /theme/bookmark`, `GET | /nearspot/bookmark` -> `GET | /bookmarks?sort={type}` <br>
`GET | /theme/bookmark/{contentId}`, `GET | /nearspot/bookmark/{contentId}` -> `GET | nearspots/{contentId}/bookmark`, `GET | themes/{contentId}/bookmark` <br>