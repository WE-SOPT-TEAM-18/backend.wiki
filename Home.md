## API 명세서
### 📌 Base URI : https://asia-northeast3-cs-netflix.cloudfunctions.net/api

| URI | 메서드 | 설명 | 담당 | 바로 가기 |
| :-----: | :-----: | :-----: | :-----: | :-----: |
| /watching | GET | 시청 중인 콘텐츠 가져오기 | 주현 | [명세서 보기](https://github.com/WE-SOPT-TEAM-18/backend/wiki/watchingGET) |
| /content/rank | GET | 랭킹 순으로 콘텐츠 가져오기 | 주현 | [명세서 보기](https://github.com/WE-SOPT-TEAM-18/backend/wiki/contentRankGET) |
| /content/:categoryNum | GET | 카테고리 별로 가져오기 | 주현 | [명세서 보기](https://github.com/WE-SOPT-TEAM-18/backend/wiki/contentCategoryNumGET) |
| /like/:id | POST | 좋아요, 좋아요 취소 | 유림 | [명세서 보기](https://github.com/WE-SOPT-TEAM-18/backend/wiki/likeIdPOST) |
| /like | GET | 좋아요 누른 콘텐츠 가져오기 | 유림 | [명세서 보기](https://github.com/WE-SOPT-TEAM-18/backend/wiki/likeGET) |