## 📜 API 명세서
### 💡 User - 회원관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/signup|POST|[🌟 회원가입](#회원가입-post-apiusersignup)|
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

- 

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

