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