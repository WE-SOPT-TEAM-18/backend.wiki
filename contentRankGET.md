# [GET] /api/content/rank

### Request-Header

`application/json`

## Response-Body
| 변수명 | 타입 | 설명 |
| :-----: | :-----: | :-----: |
| contentId | int | 컨텐츠 고유 아이디 |
| title | String | 제목 |
| rank | int | 랭킹 순위(8위까지) |
| image | String | 이미지 url |
| isLiked | boolean | 좋아요 여부 |
| rankImage | String | 해당 순위 숫자 이미지 |

<br>

- 성공
    
```json
{
	"status": 200,
	"success": true,
	"message": "컨텐츠 랭킹 조회 성공",
	"data": [
		{
			"contentId" : 3,
			"title" : "기생충",
			"image" : "imageURL/서울역",
			"rank" : 1,
			"isLike" : false,
			"rankImage" : "imageURL/1",
		},
		{
			"contentId" : 4,
			"title" : "센과 치히로의 행방불명",
			"image" : "imageURL/센과 치히로의 행방불명",
			"rank" : 2,
			"isLike" : true,
			"rankImage" : "imageURL/2",
		},
		{
			"contentId" : 76,
			"title" : "UP",
			"image" : "imageURL/UP",
			"rank" : 3,
			"isLike" : false,
			"rankImage" : "imageURL/3",
		},
		{
			"contentId" : 100,
			"title" : "극한 직업",
			"image" : "imageURL/극한 직업",
			"rank" : 4,
			"isLike" : false,
			"rankImage" : "imageURL/4",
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