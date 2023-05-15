### 💡 User - 회원관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/signup|POST|[🌟 회원가입](### - 회원가입 POST /api/user/signup)|
|/api/login|POST|🌟 로그인|
|/api/email|GET|🌟 이메일 중복체크|
|/api/user/users|GET|🌟 유저 리스트|
|/api/user/users/{id}|GET|🌟 유저 상세정보|
|/api/user/myinfo|GET|🌟 마이페이지|
|/api/user/myinfo|POST|🌟 내 정보 수정|

### 💡 Admin - 회원관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/admin/signup|GET|💖 회원가입 요청 리스트|
|/api/admin/status|POST|💖 회원가입 승인|
|/api/admin/role/list|GET|💖 전체유저 정보리스트|
|/api/admin/role/update|GET|💖 회원권한 업데이트|
|/api/admin/search|GET|💖 회원 검색(유저정보 출력)|

### 💡 User - 연차/당직관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/user/myannual|GET|🌟 내 연차 리스트|
|/api/user/myduty|GET|🌟 내 당직 리스트|
|/api/user/nextevent|GET|🌟 가장 빠른 연차당직 (D-day계산)|
|/api/user/event/add|POST|🌟 연차/당직 신청|
|/api/user/event/cancel|POST|🌟 연차/당직 신청취소(결재 전에만 가능)|
|/api/user/event/modify|POST|🌟 연차/당직 신청수정(결재 전에만 가능)|
|/api/user/event/list|GET|🌟 모든 유저 연차/당직 리스트(월별조회)|


### 💡 Admin - 연차/당직관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/admin/annual/order|POST|💖 연차 승인|
|/api/admin/duty/order|POST|💖 당직 승인|
|/api/admin/annual/request|GET|💖 연차신청 리스트|
|/api/admin/duty/request|GET|💖 당직신청 리스트|
|/api/admin/annual/approval|GET|💖 결재된 연차 리스트|
|/api/admin/duty/approval|GET|💖 결재된 당직 리스트|


### - 회원가입 POST /api/user/signup
- 회원가입 Default info
    - Role : USER
    - Status : false (관리자의 가입요청승인을 받아야 true로 변경)
### 📨 요청 데이터

```json
image 

"signupInDTO" : {
	"username":"김김김",
	"password": "aaaa1234@@",
	"email": "email2@email.com",
	"phone": "010-1111-1111"
	}
```

- Form데이터 형식
- image @RequestPart
- DTO 항목들 유효성 검사
    - username : 한글
    - password : 영문, 숫자, 특수문자 포함
    - email : 이메일주소형식에 맞춰야함
    - phone : 000-0000-0000

### 📬 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "id": 4,
        "username": "김김김",
        "email": "email2@email.com",
        "phone": "010-1111-1111",
        "imageUri": "https://yoseobara-storage.s3.ap-northeast-2.amazonaws.com/bec16a37-5164-4649-ae60-556883c1e416-0332e182-61b6-4a62-ad35-b3111641a8eb.png",
        "thumbnailUri": "https://yoseobara-storage.s3.ap-northeast-2.amazonaws.com/bec16a37-5164-4649-ae60-556883c1e416-0332e182-61b6-4a62-ad35-b3111641a8eb(thumbnail).png"
    }
}
```
### - 로그인 POST /api/login
### 📨 요청 데이터

```json
{
    "email":"ssar@nate.com",
    "password":"aaaa1234@@"
}
```

- email : 유효성 검사(이메일 형식)
- password : 영문, 숫자, 특수문자 유효성 검사

### 📬 응답 데이터

```json
Header : 토큰 반환
```

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "id": 1,
        "username": "사르",
        "email": "ssar@nate.com",
        "phone": "010-1234-1234",
        "role": "ADMIN",
        "status": true,
        "imageUri": "https://test",
        "thumbnailUri": "https://test"
    }
}
```
### - 이메일 중복체크 GET /api/email
### 요청 데이터

```json
localhost:8080/api/emailcheck?email=email2@email.com
```

- 확인할 이메일 주소 쿼리스트링에 담아 요청

### 응답 데이터

- 중복 이메일이 있을 경우 (사용 X)

```json
{
    "status": 200,
    "msg": "성공",
    "data": true
}
```

- 중복되는 이메일이 없을경우

```json
{
    "status": 200,
    "msg": "성공",
    "data": false
}
```
### - 유저리스트 GET /api/user/users
### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": [
        {
            "id": 1,
            "username": "사르",
            "email": "ssar@nate.com",
            "phone": "010-1234-1234",
            "role": "ADMIN",
            "imageUri": "https://test",
            "thumbnailUri": "https://test",
            "createAt": "2023-05-11T19:06:37.818976",
            "updateAt": "2023-05-11T19:06:37.808469"
        },
        {
            "id": 2,
            "username": "코스",
            "email": "cos@nate.com",
            "phone": "010-1234-1234",
            "role": "USER",
            "imageUri": "https://test",
            "thumbnailUri": "https://test",
            "createAt": "2023-05-11T19:06:37.965991",
            "updateAt": "2023-05-11T19:06:37.965612"
        }
    ]
```
### - 유저 상세정보 GET /api/user/users/{id}
### 요청 데이터

```json
/user/users/{id}
```

- PathVariable형식으로 User id로 정보요청

### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "id": 1,
        "username": "사르",
        "email": "ssar@nate.com",
        "phone": "010-1234-1234",
        "imageUri": "https://test",
        "thumbnailUri": "https://test",
        "role": "ADMIN",
        "status": true,
        "createdAt": "2023-05-11T19:06:37.818976",
        "updatedAt": "2023-05-11T19:06:37.808469",
		"annualCount":15
    }
}
```
### -마이페이지
### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "id": 2,
        "username": "코스",
        "email": "cos@nate.com",
        "phone": "010-1234-1234",
        "imageUri": "https://test",
        "thumbnailUri": "https://test",
        "role": "USER",
        "status": true,
        "createdAt": "2023-05-11T19:06:37.965991",
        "updatedAt": "2023-05-11T19:06:37.965612",
				"annualCount":15
    }
}
```
### 내 정보 수정 POST /api/user/myinfo
### 요청 데이터

```json
image (필수아님)
"modifyInDTO":{
									"username":"이이이",
									"password":"bbb1234!!",
									"phone":"010-1111-2222"
							}
```

- 이메일 수정불가
- 이미지는 필수아님
- 나머지 정보 필수, 유효성 검사 O

### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "id": 2,
		"username":"이이이",
		"password":"bbb1234!!",
		"phone":"010-1111-2222",
        "email": "cos@nate.com",
        "imageUri": "https://test",
        "thumbnailUri": "https://test",
        "role": "USER",
        "status": false,
        "createdAt": "2023-05-11T19:06:37.965991",
        "updatedAt": "2023-05-11T19:06:37.965612"
    }
}
```
### - 내 연차 리스트 GET /api/user/myannual
### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "eventId": 1,
                "eventType": "ANNUAL",
                "startDate": "2023-06-01",
                "endDate": "2023-06-30",
                "createdAt": "2023-05-11T19:06:38.087973",
                "updatedAt": null,
                "orderState": "WAITING"
            }
        ],
        "pageable": {
            "sort": {
                "empty": true,
                "sorted": false,
                "unsorted": true
            },
            "offset": 0,
            "pageNumber": 0,
            "pageSize": 8,
            "paged": true,
            "unpaged": false
        },
        "size": 8,
        "first": true,
        "last": true,
        "number": 0,
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
        },
        "numberOfElements": 1,
        "empty": false
    }
}
```
### - 내 당직 리스트 GET /api/user/myduty
### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "eventId": 2,
                "eventType": "DUTY",
                "startDate": "2023-06-01",
                "endDate": "2023-06-01",
                "createdAt": "2023-05-11T19:06:38.089457",
                "updatedAt": null,
                "orderState": "WAITING"
            }
        ],
        "pageable": {
            "sort": {
                "empty": true,
                "sorted": false,
                "unsorted": true
            },
            "offset": 0,
            "pageNumber": 0,
            "pageSize": 8,
            "paged": true,
            "unpaged": false
        },
        "size": 8,
        "first": true,
        "last": true,
        "number": 0,
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
        },
        "numberOfElements": 1,
        "empty": false
    }
}
```