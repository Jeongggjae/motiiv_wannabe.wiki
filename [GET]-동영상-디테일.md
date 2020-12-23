|메소드|경로|설명|
|---|---|---|
|POST|/post/:postId/detail|디테일 화면|



### Response

**동영상 읽기 성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "전체 게시글 조회 성공",
    "data": {
        "title": "불가사리로 40억을 번 서울대생의 아이디어",
        "description": "많은 세금이 들어가고 환경 문제를 야기하는 바다의 골칫덩이 불가사리에 기술을 더해 가치를 만들고 고용도 창출하고 있는 스타트업이 있습니다.\n\n환경창업대전 환경부장관상을 수상하며 주목받은 스타트업인데요, 바로 스타스테크입니다.\n\n환경 문제를 해결하며 B2G 비즈니스로 사업을 성장시켜온 것이 스타트업으로서 독특하고 의미있는 지점이라는 생각이 드는데요, 스타스테",
        "videoURL": "https://www.youtube.com/watch?v=haPB7f7NlCY&t=14s",
        "thumbnailURL": "http://img.youtube.com/vi/haPB7f7NlCY/0.jpg",
        "likeCnt": 1,
        "view_count": 1832063,
        "User": {
            "nickName": "Venti",
            "profileImage": ""
        }
    }
}
```
