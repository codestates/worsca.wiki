# 북마크
## 북마크 추가 `POST /users/bookmarks`

북마크 추가요청을 합니다.

### request

```json
POST /users/bookmarks

Authorization: bearer (발급받은 JWT토큰)

{
  "store_id": "북마크할 매장 id"
}
```

### response

### success

```json
201 Created

{
  "message": "해당 매장을 북마크목록에 추가했습니다."
}

```

### fail

1. 이미 북마크 되어있음

```json
409 Confilt

{
  "message": "이미 해당 매장이 북마크목록에 있습니다."
}
```

2. 토큰 인증 실패

토큰 인증 실패 URL ~~
나중에 추가

<br>
<br>

## 북마크 삭제 `DELETE /users/bookmarks`

북마크 삭제요청을 합니다.

### request

```json
DELETE /users/bookmarks

Authorization: bearer (발급받은 JWT토큰)

{
  "store_id": "북마크 삭제할 매장 id"
}
```

### response

### success

```json
200 OK

{
  "message": "북마크목록에서 해당 매장을 삭제하였습니다."
}

```

### fail

1. 북마크 없음

```json
404 Not Found

{
  "message": "해당 매장은 북마크목록에 없습니다."
}
```

2. 토큰 인증 실패

토큰 인증 실패 URL ~~
나중에 추가
