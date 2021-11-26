# [GET] /api/content/:categoryNum

```
📌 <strong>content 고유 num</strong> <br>
1: '지금 뜨는 콘텐츠' <br>
2: '로맨틱 TV 코미디' <br>
3: '찜하신 내 아이디는 강남미인과 비슷한 콘텐츠' <br>
4: '외국 TV 프로그램, 수상작' <br>
5: '한국 TV 프로그램, 수상작' <br>
6: 'TV 드라마, 로맨스' <br>
```

### Request-Header

`application/json`

## Request-Body
| 변수명 | 타입 | 설명 |
| :-----: | :-----: | :-----: |
| categoryNum | int | 요청한 카테고리 |

## Response-Body
| 변수명 | 타입 | 설명 |
| :-----: | :-----: | :-----: |
| contentId | int | 컨텐츠 고유 아이디 |
| title | String | 제목 |
| image | String | 이미지 url |
| isLiked | boolean | 좋아요 여부 |

<br>

- 성공
    
```json
{
	"status": 200,
	"success": true,
	"message": "카테고리별 컨텐츠 조회 성공",
	"data": {
		"category" : "지금 뜨는 콘텐츠",
		"contents" : [
			     {
				"contentId" : 3,
				"title" : "모가디슈",
				"image" : "imageURL/모가디슈",
				"isLike" : false,
			     },
			     {
				"contentId" : 33,
				"title" : "그래비티",
				"image" : "imageURL/그래비티",
				"isLike" : false,
			     },
			     {
				"contentId" : 26,
				"title" : :왕의 남자",
				"image" : "imageURL/왕의 남자",
				"isLike" : false,
			     },
			     {
				"contentId" : 88,
				"title" : "겨울왕국",
				"image" : "imageURL/겨울왕국",
				"isLike" : false,
			    }
		    ]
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