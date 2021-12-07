`GET /reviews/{reviewId}` <br>
`POST| /review` <br>
`PUT | /reviews/{reviewId}` <br>
`DELETE | /reviews/{reviewId}` <br>
<br>
`GET | /reivews/{sort}` -> `GET | /reivews?sort={type}`

## bookmark
`POST | /nearspot/bookmark`, `POST | /theme/bookmark` -> `POST | nearspots/{contentId}/bookmark`, `POST | themes/{contentId}/bookmark` <br>
`GET | /theme/bookmark`, `GET | /nearspot/bookmark` -> `GET | /bookmarks?sort={type}` <br>
`GET | /theme/bookmark/{contentId}`, `GET | /nearspot/bookmark/{contentId}` -> `GET | nearspots/{contentId}/bookmark`, `GET | themes/{contentId}/bookmark` <br>