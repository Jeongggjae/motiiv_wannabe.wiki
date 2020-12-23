|메소드|경로|설명|
|---|---|---|
|DELETE|/post/:commentidx/deletecomment|댓글 삭제|


## 요청 파라미터
|NAME|TYPE|설명|
|---|---|---|
|commentidx|STRING|취소하고 싶은 댓글 번호|


### Response

**댓글 삭제 성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "게시글 좋아요 취소하기 성공"
}
```