# 리뷰
## 리뷰 작성 `POST /stores/rivews`

리뷰 작성요청을 합니다.

### request

```json
POST /stores/rivews

Authentication: bearer (발급받은 JWT토큰)

{
  "storeId": "매장id",
  "userId": "사용자이메일",
  "content": "리뷰 내용",
  "rating": "매장 평점",
  "decibel": "매장 소음도"
}
```

### response

### 리뷰 작성 완료

```json
201 Created

{
  "message": "-임시- 리뷰 작성 완료"
}

```

### 이미 작성 했음

```json
409 Confilt

{
  "message": "-임시- 이미 리뷰를 작성함"
}
```

<br>
<br>

## 리뷰 수정 `PUT /stores/rivews`

리뷰 수정요청을 합니다.

### request

```json
PUT /stores/rivews

Authentication: bearer (발급받은 JWT토큰)

{
  "storeId": "매장id",
  "userId": "사용자이메일",
  "content": "리뷰 내용",
  "rating": "매장 평점",
  "decibel": "매장 소음도"
}
```

### response

```json
200 OK

{
  "message": "-임시- 리뷰 수정 완료"
}

```

<br>
<br>

## 리뷰 삭제 `DELETE /stroes/rivews/:rivewid`

리뷰 삭제요청을 합니다.

### request

```json
DELETE /stores/rivews/:rivewid
```

### response

```json
200 OK

{
  "message": "-임시- 리뷰 삭제 완료"
}
```