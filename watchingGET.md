# [GET] /api/watching

### Request-Header

`application/json`

## Response-Body
| 변수명 | 타입 | 설명 |
| :-----: | :-----: | :-----: |
| contentId | int | 컨텐츠 고유 아이디 |
| title | String | 제목 |
| percent | String | 퍼센트 |
| image | String | 이미지 url |
| isLiked | boolean | 좋아요 여부 |

<br>

- 성공
    
```json
{
	"status": 200,
	"success": true,
	"message": "시청 중인 콘텐츠 가져오기 성공",
	"data": [
	        {
		    "contentId" : 1,
		    "title" : "서울역",
		    "image" : "imageURL/서울역",
		    "percent" : 50,
		    "isLiked" : true,
		},
		{
		    "contentId" : 4,
		    "title" : "안시성",
		    "image" : "imageURL/안시성",
		    "percent" : 10,
		    "isLiked" : true,
		},
		{
		    "contentId" : 3,
		    "title" : "공작",
		    "image" : "imageURL/공작",
		    "percent" : 20,
		    "isLiked" : false,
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