# 사용자

## 회원가입 `POST /users/signup`

회원가입 요청을 보냅니다.

### Request

```json
POST /user/signup

{
  "email": "사용자 이메일",
  "password": "사용자 비밀번호",
  "nickname": "사용자 닉네임",
  "mobile": "사용자 핸드폰 번호"
}
```

### Response

### 회원가입 완료

```json
201 Created

{
  "data": "",
  "message": "-임시- 회원가입 성공"
}
```

### 회원가입 실패

- 잘못된 요청

    ```json
    400 Bad Request
    {
      "data": "",
      "message": "-임시- 잘못된 요청"
    }
    ```

- 이메일 중복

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

### 로그인 성공

```json
200 OK

Set-Cookie: JWT토큰

{
  "data":{
    "email": "사용자 이메일"
  },
  "message": "-임시- 로그인 성공"
}
```

### 로그인 실패

```json
401 Unauthorized

{
  "message": "-임시- 로그인 실패"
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

## 마이페이지 `GET /mypage/:userid`

마이페이지에 표시될 정보를 요청합니다.
유저정보, 유저즐겨찾기 등

### request

```json
GET /mypage/:userid

Authentication: bearer (발급받은JWT토큰)
```

### response

### 요청 완료

```json
200 OK

{
  "email": "사용자 이메일",
  "nickname": "사용자 닉네임",
  "bookmark": [
    {
      "storeId": "매장 id"
    },
    ,,,
  ]
}
```

### JWT토큰 권한인증 실패

```json
401 Unauthorized

{
  "message": "-임시- 토큰 인증 실패"
}
```
