# [GET] /api/like/:id

### Request-Header

`application/json`


## Response-Body
| 변수명 | 타입 | 설명 |
| :-----: | :-----: | :-----: |
| contentId | int | 컨텐츠 고유 아이디 |
| title | String | 제목 |
| imageRow | String | 가로 이미지 url |
| imageColumn | String | 세로 이미지 url |

<br>

- 성공
    
```json
{
	"status": 200,
	"success": true,
	"message": "좋아요 누른 컨텐츠 조회 성공",
	"data": [
		{
			"contentId" : 38,
			"title" : "백두산",
			"imageRow" : "imageURL/백두산",
			"imageColumn" : "imageURL/백두산",
		},
		{
			"contentId" : 3,
			"title" : "극한직업",
			"imageRow" : "imageURL/극한직업",
			"imageColumn" : "imageURL/극한직업",
		},
		{
			"contentId" : 334,
			"title" : "슬기로운 의사생활",
			"imageRow" : "imageURL/슬기로운 의사생활",
			"imageColumn" : "imageURL/슬기로운 의사생활",
		}
		]
}
```
    
- 실패
    
```json
{
       "status": 404,
       "success": false,
       "message": "서버 또는 DB로 인한 오류"
}
```
    
```json
{
       "status": 500,
       "success": false,
       "message": "서버 내부 오류"
}
```