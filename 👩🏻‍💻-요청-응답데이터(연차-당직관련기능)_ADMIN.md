## 연차신청 리스트 GET /api/admin/annual/request
### 📬 응답데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "userEmail": "cos@nate.com",
                "eventId": 1,
                "userName": "코스",
                "userRole": "USER",
                "eventType": "ANNUAL",
                "orderId": 1,
                "startDate": "2023-06-01",
                "endDate": "2023-06-05",
                "orderState": "WAITING",
                "imgUrl": "https://test",
                "thumbnailUri": "https://test",
                "createdAt": "2023-05-14T00:29:48.441385"
            }
        ],
        "pageable": {
            "sort": {
                "empty": false,
                "unsorted": false,
                "sorted": true
            },
            "offset": 0,
            "pageNumber": 0,
            "pageSize": 8,
            "paged": true,
            "unpaged": false
        },
        "last": true,
        "totalPages": 1,
        "totalElements": 1,
        "first": true,
        "number": 0,
        "sort": {
            "empty": false,
            "unsorted": false,
            "sorted": true
        },
        "size": 8,
        "numberOfElements": 1,
        "empty": false
    }
}
```

## 당직신청 리스트 GET /api/admin/duty/request
### 📬 응답데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "userEmail": "cos@nate.com",
                "eventId": 1,
                "userName": "코스",
                "userRole": "USER",
                "eventType": "ANNUAL",
                "orderId": 1,
                "startDate": "2023-06-01",
                "endDate": "2023-06-05",
                "orderState": "WAITING",
                "imgUrl": "https://test",
                "thumbnailUri": "https://test",
                "createdAt": "2023-05-14T00:29:48.441385"
            }
        ],
        "pageable": {
            "sort": {
                "empty": false,
                "unsorted": false,
                "sorted": true
            },
            "offset": 0,
            "pageNumber": 0,
            "pageSize": 8,
            "paged": true,
            "unpaged": false
        },
        "last": true,
        "totalPages": 1,
        "totalElements": 1,
        "first": true,
        "number": 0,
        "sort": {
            "empty": false,
            "unsorted": false,
            "sorted": true
        },
        "size": 8,
        "numberOfElements": 1,
        "empty": false
    }
}
```

## 연차승인 POST /api/admin/annual/order
### 📨 요청데이터

```json
{
    "eventId" : 1,
    "orderState" : "REJECTED"
}
```

- orderState→ `APPROVED` OR `REJECTED`
- `APPROVED` : 승인
- `REJECTED` : 반려

### 📬응답데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "eventId": 1,
        "userName": "코스",
        "userEmail": "cos@nate.com",
        "userRole": "USER",
        "eventType": "ANNUAL",
        "id": 1,
        "startDate": "2023-06-01",
        "endDate": "2023-06-30",
        "orderState": "REJECTED",
        "approvalUser": "코스"
    }
}
```

## 당직승인 POST /api/admin/duty/order
### 📨 요청데이터

```json
{
    "eventId" : 1,
    "orderState" : "REJECTED"
}
```

- orderState→ `APPROVED` OR `REJECTED`

### 📬 응답데이터
```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "eventId": 1,
        "userName": "코스",
        "userEmail": "cos@nate.com",
        "userRole": "USER",
        "eventType": "ANNUAL",
        "id": 1,
        "startDate": "2023-06-01",
        "endDate": "2023-06-30",
        "orderState": "REJECTED",
        "approvalUser": "코스"
    }
}
```

## 연차승인 리스트 GET /api/admin/annual/approval
### 📨 요청데이터(쿼리스트링)

```json
/api/admin/annual/approval?type=email&keyword=cos
```

- type→ 검색타입 지정 (`username` OR `email`)
- keyword→ 검색어
- 검색타입 없을 경우 네임으로 검색,
- keyword, type없을 경우 전체리스트 불러옴

### 📬 응답데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "eventId": 6,
                "userName": "코스",
                "userEmail": "cos@nate.com",
                "userRole": "USER",
                "eventType": "ANNUAL",
                "orderId": 6,
                "startDate": "2023-05-06",
                "endDate": "2023-05-06",
                "orderState": "APPROVED",
                "approvalUser": "사르",
                "imgUrl": "https://test",
                "thumbnailUri": "https://test",
                "updatedAt": "2023-05-13T23:29:23.194789"
            }
        ],
        "pageable": {
            "sort": {
                "empty": false,
                "sorted": true,
                "unsorted": false
            },
            "offset": 0,
            "pageNumber": 0,
            "pageSize": 8,
            "paged": true,
            "unpaged": false
        },
        "last": true,
        "totalElements": 1,
        "totalPages": 1,
        "size": 8,
        "number": 0,
        "sort": {
            "empty": false,
            "sorted": true,
            "unsorted": false
        },
        "first": true,
        "numberOfElements": 1,
        "empty": false
    }
}
```
## 당직승인 리스트 GET /api/admin/duty/approval
### 📨 요청데이터(쿼리스트링)

```json
/api/admin/duty/approval?type=email&keyword=cos
```

- type→ 검색타입 지정 (`username` OR `email`)
- keyword→ 검색어
- 검색타입 없을 경우 네임으로 검색,
- keyword, type없을 경우 전체리스트 불러옴

### 📬 응답데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "eventId": 5,
                "userName": "코스",
                "userEmail": "cos@nate.com",
                "userRole": "USER",
                "eventType": "DUTY",
                "orderId": 5,
                "date": "2023-05-06",
                "orderState": "APPROVED",
                "approvalUser": "사르",
                "imgUrl": "https://test",
                "thumbnailUri": "https://test",
                "updatedAt": "2023-05-13T23:29:09.855165"
            }
        ],
        "pageable": {
            "sort": {
                "empty": false,
                "unsorted": false,
                "sorted": true
            },
            "offset": 0,
            "pageNumber": 0,
            "pageSize": 10,
            "paged": true,
            "unpaged": false
        },
        "last": true,
        "totalPages": 1,
        "totalElements": 1,
        "first": true,
        "number": 0,
        "size": 10,
        "sort": {
            "empty": false,
            "unsorted": false,
            "sorted": true
        },
        "numberOfElements": 1,
        "empty": false
    }
}
```