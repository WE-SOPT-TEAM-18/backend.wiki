# [GET] /api/like/:id

### Request-Header

`application/json`


## Request-Body
| 변수명 | 타입 | 설명 |
| :-----: | :-----: | :-----: |
| id | int | 콘텐츠 고유 id (contentId) |

## Response-Body
| 변수명 | 타입 | 설명 |
| :-----: | :-----: | :-----: |
| contentId | int | 컨텐츠 고유 아이디 |
| title | String | 제목 |
| isLiked | boolean | 좋아요 여부 |

<br>

- 성공
    
```json
{
	"status": 200,
	"success": true,
	"message": "카테고리별 컨텐츠 조회 성공",
	"data": {
			"contentId" : 3,
			"title" : "백두산",
			"isLiked" : true
		}
}

```
    
- 실패
    
```json
{
       "status": 400,
       "success": false,
       "message": "필요한 값이 없습니다."
}
```
 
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