|메소드|경로|설명|
|---|---|---|
|POST|/post/:postId/createcomment|댓글 추가|
|POST|/post/:postId/deletecomment|댓글 삭제|


### Body
```
{
  "UserId":"5e009585beecc40d80a4c835",
  "content":"댓글추가한당"
}
```

### Response

**댓글 추가 성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "게시글 생성 완료",
    "data": {
        "comments": {
            "PostId": "6",
            "UserId": "1",
            "content": "aaa",
            "updatedAt": "2020-12-22T16:39:21.147Z",
            "createdAt": "2020-12-22T16:39:21.147Z"
        },
        "userInfo": {
            "nickName": "Venti",
            "profileImage": ""
        }
    }
}
```
**댓글 삭제 성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "게시글 좋아요 취소하기 성공"
}
```