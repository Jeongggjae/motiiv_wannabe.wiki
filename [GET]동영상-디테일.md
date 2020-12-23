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
        "title": "사업 실패 후 독서실 프렌차이즈 2년 만에 연 매출 1",
        "description": "초고속 성장하고 있는 오프라인 기반의 에듀테크 스타트업 작심 독서실의 창업자 강남구 대표의 이야기입니다.\n\n고등학교 때부터 옷 장사를 하고 대학에 진학하지 않고 티켓몬스터, 그루폰 등에서 어린 나이에 영업왕, 억대 연봉을 달성하며 유명해져서 TV에도 몇 번 나왔었는데요, 베스트셀러 작가가 되며 유명해졌던 그는 군입대와 사업으로 인한 빚을 지게 되면서 대중들",
        "videoURL": "https://www.youtube.com/watch?v=k8KeSooxtzg",
        "thumbnailURL": "https://img.youtube.com/vi/k8KeSooxtzg/0.jpg",
        "likeCnt": 3,
        "view_count": 340565
    }
}
```
