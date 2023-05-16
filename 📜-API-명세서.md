## 💡 User - 회원관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/signup|POST|[🌟 회원가입](#---회원가입-POST-/api/user/signup)|
|/api/login|POST|🌟 로그인|
|/api/email|GET|🌟 이메일 중복체크|
|/api/user/users|GET|🌟 유저 리스트|
|/api/user/users/{id}|GET|🌟 유저 상세정보|
|/api/user/myinfo|GET|🌟 마이페이지|
|/api/user/myinfo|POST|🌟 내 정보 수정|

## 💡 Admin - 회원관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/admin/signup|GET|💖 회원가입 요청 리스트|
|/api/admin/status|POST|💖 회원가입 승인|
|/api/admin/role/list|GET|💖 전체유저 정보리스트|
|/api/admin/role/update|GET|💖 회원권한 업데이트|
|/api/admin/search|GET|💖 회원 검색(유저정보 출력)|

## 💡 User - 연차/당직관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/user/myannual|GET|🌟 내 연차 리스트|
|/api/user/myduty|GET|🌟 내 당직 리스트|
|/api/user/nextevent|GET|🌟 가장 빠른 연차당직 (D-day계산)|
|/api/user/event/add|POST|🌟 연차/당직 신청|
|/api/user/event/cancel|POST|🌟 연차/당직 신청취소(결재 전에만 가능)|
|/api/user/event/modify|POST|🌟 연차/당직 신청수정(결재 전에만 가능)|
|/api/user/event/list|GET|🌟 모든 유저 연차/당직 리스트(월별조회)|


## 💡 Admin - 연차/당직관련 기능
|API Path|HTTP Method|기능|
|------|---|---|
|/api/admin/annual/order|POST|💖 연차 승인|
|/api/admin/duty/order|POST|💖 당직 승인|
|/api/admin/annual/request|GET|💖 연차신청 리스트|
|/api/admin/duty/request|GET|💖 당직신청 리스트|
|/api/admin/annual/approval|GET|💖 결재된 연차 리스트|
|/api/admin/duty/approval|GET|💖 결재된 당직 리스트|



## 내 연차 리스트 GET /api/user/myannual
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
## 내 당직 리스트 GET /api/user/myduty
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
## 가장 빠른 연차/당직 (D-day) GET /api/user/nextevent
### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "nextAnnualDate": "2023-05-14",
        "annualDDay": 3,
        "nextDutyDate": null,
        "dutyDDay": null
    }
}
```

## 연차/당직 신청 POST /api/user/event/add
### 요청 데이터

```json
{
		"eventType":"ANNUAL"
		"startDate":"yyyy-MM-dd"
		"endDate":"yyyy-MM-dd"
		"count":3
}
```

- eventType : 연차 → `ANNUAL` | 당직 → `DUTY`
- 연차일 경우 startDate, endDate, count(연차사용일) 모두 작성
- 당직일 경우 startDate에 당직일 작성

### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "eventId": 3,
        "userId": 2,
        "eventType": "ANNUAL",
        "id": 2,
        "startDate": "2023-05-14",
        "endDate": "2023-05-19",
        "createdAt": "2023-05-11T20:53:11.542257",
        "updatedAt": null
    }
}
```

- 당직일 경우
    - eventType: `DUTY` 로 반환
    - 당직일: date로 반환

## 연차/당직 신청취소 POST /api/user/event/cancel
### 요청 데이터

```json
{
		"eventId":3,
		"eventType":"DUTY"
}
```

- eventType : `ANNUAL|DUTY`

### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": true
}
```

- 이미 승인처리된 이벤트 취소 불가
- 실패할 경우 500에러

## 연차/당직 신청수정 POST /api/user/event/modify
### 요청 데이터

```json
{
	"eventId":4
	"eventType":"ANNUAL"
	"startDate":"yyyy-MM-dd"
	"endDate":"yyyy-MM-dd"
	"count":3
}
```

### 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "eventId": 4,
        "userId": 2,
        "eventType": "ANNUAL",
        "startDate": "2023-05-14",
        "endDate": "2023-05-19",
	"count":3,
        "createdAt": "2023-05-11T20:53:11.542257",
        "updatedAt": null
    }
}
```
## 연차/당직 리스트 (월별조회) GET /api/user/event/list
### 요청 데이터

```json
/api/user/event/list?eventType=ANNUAL&yearMonth=2023-05
```

- eventType : `ANNUAL or DUTY` 없으면 같이 조회
- yearMonth : `yyyy-mm` 없으면 전체 기간 조회
- eventType, yearMonth → 설정안하면 모든 리스트 출력
    - 파라미터 넣는 법 및 예시
    `/api/user/event/list`
    → 아무 것도 없으면 디폴트로만
    연차+당직, 전체기간
    `/api/user/event/list?eventType=ANNUAL&yearMonth=2023-05`
    → 연차, 5월

## 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": [
        {
            "eventId": 3,
            "userId": 2,
            "userName": "코스",
            "userEmail": "cos@nate.com",
            "userImageUri": "https://test",
            "userThumbnailUri": "https://test",
            "eventType": "ANNUAL",
            "id": null,
            "startDate": "2023-05-06",
            "endDate": "2023-05-06",
            "createdAt": "2023-05-12T18:12:53.78334",
            "updatedAt": null,
            "orderState": null
        },
        {
            "eventId": 4,
            "userId": 2,
            "userName": "코스",
            "userEmail": "cos@nate.com",
            "userImageUri": "https://test",
            "userThumbnailUri": "https://test",
            "eventType": "ANNUAL",
            "id": null,
            "startDate": "2023-05-06",
            "endDate": "2023-05-06",
            "createdAt": "2023-05-12T18:12:55.949204",
            "updatedAt": null,
            "orderState": null
        },
        {
            "eventId": 5,
            "userId": 2,
            "userName": "코스",
            "userEmail": "cos@nate.com",
            "userImageUri": "https://test",
            "userThumbnailUri": "https://test",
            "eventType": "ANNUAL",
            "id": null,
            "startDate": "2023-05-06",
            "endDate": "2023-05-06",
            "createdAt": "2023-05-12T18:12:56.641094",
            "updatedAt": null,
            "orderState": null
        }
    ]
}
```
- DTO 를 돌려써서 오더스테이트가 null 로 나오지만 모두 승인된 연차당직만 보임
