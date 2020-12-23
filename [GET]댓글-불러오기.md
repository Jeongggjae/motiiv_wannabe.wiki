|메소드|경로|설명|
|---|---|---|
|POST|/post/:postId/getcomment|댓글 가져오기|



### Response

**댓글 불러오기 성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "전체 게시글 조회 성공",
    "data": [
        {
            "content": "asd",
            "User": {
                "nickName": "Venti",
                "profileImage": ""
            }
        },
        {
            "content": "asdd",
            "User": {
                "nickName": "영진상",
                "profileImage": null
            }
        }
    ]
}
```
