# 목차
- [시작](https://github.com/codestates/worsca/wiki/%5B-API-%5D-%EC%8B%9C%EC%9E%91)
- [사용자](https://github.com/codestates/worsca/wiki/%5B-API-%5D-%EC%82%AC%EC%9A%A9%EC%9E%90)
- [매장](https://github.com/codestates/worsca/wiki/%5B-API-%5D-%EB%A7%A4%EC%9E%A5)
- [리뷰](https://github.com/codestates/worsca/wiki/%5B-API-%5D-%EB%A6%AC%EB%B7%B0)

# document http 표시 형식

해당 문서에선 요청과 응답의 형식을 아래와 같은 방법으로 작성됩니다.

### form

```json
method end-point (requset) / status-code message (response)

header

{
  "body"
}
```

### request 예시

```json
POST /hello/world

Authentication: bearer "발급받은JWT토큰"

{
  "data": "hello world"
}
```

### response 예시

```json
200 OK

Set-Cookie: hello=world

{
  "message": "안녕하세요"
}
```