![스크린샷_2021-08-24_오전_9.09.32-removebg-preview.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9b198d7d-2c42-4e32-8a8b-db548e76d5cc/스크린샷_2021-08-24_오전_9.09.32-removebg-preview.png)

- document http 표시 형식

    해당 문서에선 요청과 응답의 형식을 아래와 같은 방법으로 작성됩니다.

    ## form

    ```json
    method end-point (requset) / status-code message (response)

    header

    {
    	body
    }
    ```

    ## request 예시

    ```json
    POST /hello/world

    Authentication: bearer [발급받은JWT토큰]

    {
    	"data": "hello world"
    }
    ```

    ## response 예시

    ```json
    200 OK

    Set-Cookie: hello=world

    {
    	"message": "안녕하세요"
    }
    ```

# 시작

- 메인페이지 `GET /`

    메인페이지 받아올 수 있습니다.

    ## request

    ```json
    GET /
    ```

    ## response

    웹페이지

# 사용자

- 회원가입 `POST /users/signup`

    > POST /user/signup

    회원가입 요청을 보냅니다.

    ## Request

    ```json
    POST /user/signup

    {
    	"email": "사용자 이메일",
    	"password": "사용자 비밀번호",
    	"nickname": "사용자 닉네임",
    	"mobile": "사용자 핸드폰 번호"
    }
    ```

    ## Response

    ### 회원가입 완료

    ```json
    201 Created

    {
    	"data": "",
    	"message": "-임시- 회원가입 성공"
    }
    ```

    ### 회원가입 실패

    잘못된 요청

    ```json
    400 Bad Request
    {
    	"data": "",
    	"message": "-임시- 잘못된 요청"
    }
    ```

    이메일 중복

    ```json
    409 Conflict

    {
    	"message": "-임시- 이메일 중복"
    }
    ```

- 로그인 `POST /users/signin`

    > POST users/signin

    ## request

    ```json
    POST users/signin
    {
    	"email": "사용자 이메일",
    	"password": "사용자 비밀번호"
    }
    ```

    ## response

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

- 로그아웃 `POST /users/logout`

    로그아웃 요청을 보냅니다.

    ## request

    ```json
    POST /users/logout

    {
    	"userId": "사용자 이메일"
    }
    ```

    ## response

    ```json
    200 OK

    {
    	"message": "-임시- 로그아웃 완료"
    }
    ```

- 마이페이지 `GET /mypage/:userid`

    마이페이지에 표시될 정보를 요청합니다.
    유저정보, 유저즐겨찾기 등

    ## request

    ```json
    GET /mypage/:userid

    Authentication: bearer [발급받은JWT토큰]
    ```

    ## response

    ### 요청 완료

    ```json
    200 OK

    {
    	"email": "사용자 이메일",
    	"nickname": "사용자 닉네임",
    	"bookmark": [
    		{
    			storeId: "매장 id"
    		},
    		...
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

# 매장

- 매장 검색 `POST /stores/search`

    > 해당조건에 따른 매장을 검색 요청합니다.

    ## request

    ```json
    POST /search/stores

    {
    	"KEY": "VALUE",
    	...
    }
    ```

    [request parameters](https://www.notion.so/8c0b48f293604389b1ee4140b7e7bc69)

    ## response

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

- 매장 정보 `GET /stores/:storeid`

    > GET /stores/:storeid

    매장 정보를 요청합니다.

    ## request

    ```json
    GET /stores/:storeid
    ```

    ## response

    ```json
    200 OK

    {
    	"store": {
    		"rating": "매장 평점",
    		"number": "매장 번호",
    		"decibel": "매장 소음도",
    		"name": "매장 이름",
    		"address": "매장 주소",
    		"description": "매장 설명",
    		"hompage": "매장홈페이지 주소",
    		"hashtag": [
    			{
    				"tagId": "태그 id",
    				"tag": "tag명"
    			}
    		]
    		"menu": [
    			{
    				"menu": "메뉴명",
    				"price": "메뉴가격"
    			}
    		],
    		"review": [
    			{
    				"userId": "리뷰 작성자 이메일",
    				"contents": "리뷰 내용"
    			},
    			...
    		]
    	}
    }
    ```

- 매장 등록 `POST /stores`

    > 매장 등록 요청합니다.

    ## request

    ```json
    POST /stores

    Authentication: [발급받은 점주JWT토큰]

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

    ## response

    ```json
    200 OK

    {
    	"message": "-임시- 매장 등록 완료"
    }
    ```

# 리뷰

- 리뷰 작성 `POST /stores/rivews`

    리뷰 작성요청을 합니다.

    ## request

    ```json
    POST /stores/rivews

    Authentication: bearer [발급받은 JWT토큰]

    {
    	"storeId": "매장id",
    	"userId": "사용자이메일",
    	"content": "리뷰 내용",
    	"rating": "매장 평점",
    	"decibel": "매장 소음도"
    }
    ```

    ## response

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

- 리뷰 수정 `PUT /stores/rivews`

    리뷰 수정요청을 합니다.

    ## request

    ```json
    PUT /stores/rivews

    Authentication: bearer [발급받은 JWT토큰]

    {
    	"storeId": "매장id",
    	"userId": "사용자이메일",
    	"content": "리뷰 내용",
    	"rating": "매장 평점",
    	"decibel": "매장 소음도"
    }
    ```

    ## response

    ```json
    200 OK

    {
    	"message": "-임시- 리뷰 수정 완료"
    }

    ```

- 리뷰 삭제 `DELETE /stroes/rivews/:rivewid`

    리뷰 삭제요청을 합니다.

    ## request

    ```json
    DELETE /stores/rivews/:rivewid
    ```

    ## response

    ```json
    200 OK

    {
    	"message": "-임시- 리뷰 삭제 완료"
    }
    ```