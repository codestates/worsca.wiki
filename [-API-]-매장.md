## 매장 정보 `GET /stores/:storeid`

매장 정보를 요청합니다.

### request

```json
GET /stores/:storeid
```

### response

```json
200 OK

{
  "store_id": "매장 id",
  "owner_id": "매장 소유자 id",
  "total_rating": "평점 합계",
  "total_decibel": "소음도 합계",
  "total_reviewers": "리뷰 작성자 총합",
  "reviews": [
    {
      "id": "리뷰 고유id",
      "user_email": "리뷰 작성자 이메일",
      "store_id": "리뷰 작성된 매장 id",
      "contents": "리뷰 내용",
      "rating": "리뷰 평점",
      "decibel": "리뷰 소음도 평점",
      "createdAt": "리뷰 생성 날짜",
      "updatedAt": "리뷰 수정 날자"
    },
    "..."
  ]
}
```

<br>
<br>

## 여러 매장 정보 `POST /stores`

여러 매장 정보를 요청합니다.

### request

```json
POST /stores

{
  "storeList":["storeId", "..."]
}
```

### response

```json
200 OK

{
  "stores": [
    {
      "store_id": "매장 id",
      "owner_id": "매장 소유자 id",
      "total_rating": "평점 합계",
      "total_decibel": "소음도 합계",
      "total_reviewers": "리뷰 작성자 총합",
      "reviews": [
        {
          "id": "리뷰 고유id",
          "user_email": "리뷰 작성자 이메일",
          "store_id": "리뷰 작성된 매장 id",
          "contents": "리뷰 내용",
          "rating": "리뷰 평점",
          "decibel": "리뷰 소음도 평점",
          "createdAt": "리뷰 생성 날짜",
          "updatedAt": "리뷰 수정 날자"
        },
        "..."
      ]
    },
    "..."
  ]
}
```

<br>
<br>

# 구현 보류중
## 매장 검색 `POST /stores/search`

해당조건에 따른 매장을 검색 요청합니다.

### request

```json
POST /search/stores

{
  "KEY": "VALUE",
  ...
}
```
KEY|VALUE|설명|필수값
---|---|---|---
rating|0~10|매장 평점|x
decibel|0~10|매장 소음도|x
name|string|매장 이름|x
address|string|매장 주소|x
hashtag|[string]|해시 태그|x


### response

### 검색 성공 (검색된 매장 1개 이상)

```json
200 OK

{
  "stores": [
    {
      "store_id": "매장 아이디"
    },
    ...
  ]
}
```

### 검색 결과 없음 (검색된 매장 하나도 없음)

```json
204 No Content
{
  "message": "-임시- 검색결과 없음"
}
```

<br>
<br>

## 매장 등록 `POST /stores`

매장 등록 요청합니다.

### request

```json
POST /stores

Authentication: (발급받은 점주JWT토큰)

{
  "number": "매장 번호",
  "name": "매장 이름",
  "address": "매장 주소",
  "description": "매장 설명",
  "hompage": "매장 홈페이지주소",
  "menu": [
    {
      "menu": "메뉴명",
      "price": "메뉴가격"
    },
    ...
  ]
}
```

### response

```json
200 OK

{
	"message": "-임시- 매장 등록 완료"
}
```
