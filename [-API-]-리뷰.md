# 리뷰
## 리뷰 작성 `POST /stores/:storeId/rivews/:email`

리뷰 작성요청을 합니다.

### request

```json
POST /stores/:storeId/rivews/:email

Authorization: bearer (발급받은 JWT토큰)

{
  "content": "리뷰 내용",
  "rating": "매장 평점",
  "decibel": "매장 소음도"
}
```

### response

### success

```json
201 Created

{
  "review": {
    "id": "리뷰 고유id",
    "user_email": "리뷰 작성자 이메일",
    "store_id": "리뷰가 작성되어있는 매장 id",
    "contents": "리뷰 내용",
    "ratring": "리뷰 평점",
    "decibel": "리뷰 소음도 평점",
    "createdAt": "리뷰 생성 날짜",
    "updatedAt": "리뷰 수정 날짜"
  },
  "message": "리뷰가 작성 되었습니다."
}

```

### fail

```json
409 Confilt

{
  "review": {
    "id": "리뷰 고유id",
    "user_email": "리뷰 작성자 이메일",
    "store_id": "리뷰가 작성되어있는 매장 id",
    "contents": "리뷰 내용",
    "ratring": "리뷰 평점",
    "decibel": "리뷰 소음도 평점",
    "createdAt": "리뷰 생성 날짜",
    "updatedAt": "리뷰 수정 날짜"
  },
  "message": "이미 리뷰를 작성했습니다."
}
```

<br>
<br>

## 리뷰 수정 `PUT /stores/rivews/:reviewId`

리뷰 수정요청을 합니다.

### request

```json
PUT /stores/rivews/:reviewId

Authorization: bearer (발급받은 JWT토큰)

{
  "content": "리뷰 내용",
  "rating": "매장 평점",
  "decibel": "매장 소음도"
}
```

### response

### success

1. 리뷰 수정 완료
```json
200 OK

{
  "review": {
    "id": "리뷰 고유id",
    "user_email": "리뷰 작성자 이메일",
    "store_id": "리뷰가 작성되어있는 매장 id",
    "contents": "리뷰 내용",
    "ratring": "리뷰 평점",
    "decibel": "리뷰 소음도 평점",
    "createdAt": "리뷰 생성 날짜",
    "updatedAt": "리뷰 수정 날짜"
  },
  "message": "리뷰가 수정되었습니다."
}
```

2. 해당 리뷰 없음

```json
204 No Content

{
  "message": "해당 리뷰가 없습니다."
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

### success

1. 삭제 완료

```json
200 OK

{
  "message": "리뷰가 삭제되었습니다."
}
```

2. 해당 리뷰 없음

```json
204 No Content

{
  "message": "해당 리뷰가 없습니다."
}
```