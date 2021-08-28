# 사용자

## 회원가입 `POST /users/signup`

회원가입 요청을 보냅니다.

### Request

```json
POST /users/signup

{
  "email": "사용자 이메일",
  "password": "사용자 비밀번호",
  "nickname": "사용자 닉네임",
}
```

### Response

### success

- 회원가입 완료

    ```json
    201 Created

    {
      "user": {
        "email": "회원가입한 이메일",
        "nickname": "회원가입한 닉네임"
      },
      "message": "-임시- 회원가입 성공"
    }
    ```

### fail

1. 잘못된 요청
   요청항목이 부족하거나 초과될 때, 유효성에 맞지 않을 때
    ```json
    400 Bad Request
    {
      "message": "-임시- 잘못된 요청"
    }
    ```

2. 이메일 중복

    ```json
    409 Conflict

    {
      "message": "-임시- 이메일 중복"
    }
    ```

<br>
<br>

## 로그인 `POST users/signin`

로그인 요청을 보냅니다.

### request

```json
POST users/signin
{
  "email": "사용자 이메일",
  "password": "사용자 비밀번호"
}
```

### response

### success

```json
200 OK

Set-Cookie: JWT토큰

{
  "user":{
    "email": "사용자 이메일",
    "nickname": "사용자 닉네임"
  },
  "message": "-임시- 로그인 성공"
}
```

### fail

1. 해당 유저가 존재하지 않음
    ```json
    401 Unauthorized

    {
      "message": "-임시- 해당 유저 존재하지 않음"
    }
    ```
2. 비밀번호가 일치하지 않음
    ```json
    401 Unauthorized
    
    {
      "message": "-임시- 비밀번호 일치하지 않음
    }
    ```


<br>
<br>

## 로그아웃 `POST /users/logout`

로그아웃 요청을 보냅니다.

### request

```json
POST /users/logout

{
  "userId": "사용자 이메일"
}
```

### response

```json
200 OK

{
  "message": "-임시- 로그아웃 완료"
}
```

<br>
<br>

## 마이페이지 `GET /users/mypage/:email`

마이페이지에 표시될 정보를 요청합니다.
유저정보, 유저즐겨찾기 등

### request

```json
GET /users/mypage/:email

Authorization: bearer (발급받은JWT토큰)
```

### response

### success

```json
200 OK

{
  "email": "사용자 이메일",
  "nickname": "사용자 닉네임",
  "reviews":[
    {
      "id": "review 고유 아이디",
      "user_email": "review 작성자 이메일",
      "store_id": "review가 작성된 매장",
      "contents": "review 내용",
      "rating": "매장 평가점수",
      "decibel": "매장 소음도",
      "caretedAt": "YYYY-MM-DDTHH:MM:SS.000Z",
      "updatedAt": "YYYY-MM-DDTHH:MM:SS.000Z"  
    },
    "..."
  ],
  "bookmark": [
    {
      "storeId": "북마크한 매장 id",
      "total_rating": "매장 평가점수 총 합계",
      "total_decibel": "매장 소음도 총 합계",
      "total_reviewers": "review 총 갯수"
    },
    "..."
  ]
}
```

### fail

1. JWT토큰 권한인증 실패

```json
401 Unauthorized

{
  "message": "-임시- 토큰 인증 실패"
}
```

2. 해당 유저 존재하지않음

```json
401 Unauthorized

{
  "message": "해당 유저가 존재하지 않습니다.
}
```

<br>
<br>

## 계정 삭제 `POST /users/deleteaccount`

계정삭제 요청을 보냅니다.

### request

```json
POST /users/deleteaccount

Authorization: bearer (발급받은JWT토큰)

{
  "email": "사용자 이메일",
  "password": "사용자 비밀번호"
}
```

### response

### success

```json
200 OK

{
  "message":"-임시- 삭제 완료"
}
```

### fail

1. 해당 유저 존재하지 않음

```json
401 Unauthorized

{
  "message": "-임시- 해당 유저 존재하지 않음"
}
```

2. 비밀번호가 일치하지 않음

```json
401 Unauthorized

{
  "message": "-임시- 비밀번호가 일치하지 않음"
}
```
