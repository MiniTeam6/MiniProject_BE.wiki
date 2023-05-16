## 회원가입 요청 리스트 GET /api/admin/signup/list
### 📬 응답 데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "id": 4,
                "createAt": "2023-05-09T15:42:21.423681",
                "imageUri": "imageUri",
                "username": "김김김",
                "email": "email222@email.com",
                "role": "USER"
            },
            {
                "id": 3,
                "createAt": "2023-05-09T15:36:53.758496",
                "imageUri": "https://test",
                "username": "러브",
                "email": "love@nate.com",
                "role": "USER"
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
        "totalElements": 2,
        "number": 0,
        "sort": {
            "empty": false,
            "unsorted": false,
            "sorted": true
        },
        "first": true,
        "size": 10,
        "numberOfElements": 2,
        "empty": false
    }
}
```
## 회원가입 승인 POST /api/admin/status
### 📨 요청데이터

```java
{
        "username": "김김김",
        "email": "email222@email.com"
}
```

### 📬 응답데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "id": 4,
        "username": "김김김",
        "email": "email222@email.com",
        "role": "USER"
    }
}

## 유저 정보리스트 GET /api/admin/role/list(이름순 정렬), /api/admin/role/list/sort
### 📬 응답데이터

```java
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "id": 2,
                "createAt": "2023-05-09T16:14:23.119001",
                "updateAt": "2023-05-09T16:14:23.118629",
                "imageUri": "https://test",
                "username": "코스",
                "email": "cos@nate.com",
                "role": "USER"
            },
            {
                "id": 1,
                "createAt": "2023-05-09T16:14:22.967182",
                "updateAt": "2023-05-09T16:14:22.956612",
                "imageUri": "https://test",
                "username": "사르",
                "email": "ssar@nate.com",
                "role": "ADMIN"
            },
            {
                "id": 4,
                "createAt": "2023-05-09T16:14:31.833082",
                "updateAt": "2023-05-09T16:14:39.091332",
                "imageUri": "imageUri",
                "username": "김김김",
                "email": "email222@email.com",
                "role": "USER"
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
            "pageSize": 10,
            "paged": true,
            "unpaged": false
        },
        "last": true,
        "totalPages": 1,
        "totalElements": 3,
        "size": 10,
        "sort": {
            "empty": false,
            "sorted": true,
            "unsorted": false
        },
        "number": 0,
        "first": true,
        "numberOfElements": 3,
        "empty": false
    }
}
```
## 회원 권한 업데이트 POST /api/admin/role/update
### 📨 요청데이터

```java
{
    "email":"cos@nate.com",
    "role":"ADMIN"
}
```

- role권한-  `ADMIN` OR `USER`

### 📬 응답데이터

```java
{
    "status": 200,
    "msg": "성공",
    "data": {
        "username": "코스",
        "email": "cos@nate.com",
        "role": "ADMIN"
    }
}
```
## 회원검색(유저정보 출력) GET /api/admin/search
### 📨 요청데이터

```json
localhost:8080/api/admin/search?type=email&keyword=cos
```

- searchType→ `username` OR `email`
- keyword →검색어
- 둘 다 지정되지 않았다면 전체 리스트 출력
- 검색타입 지정x→ 기본값 username

### 📬 응답데이터

```json
{
    "status": 200,
    "msg": "성공",
    "data": {
        "content": [
            {
                "id": 2,
                "createAt": "2023-05-09T16:14:23.119001",
                "imageUri": "https://test",
                "username": "코스",
                "email": "cos@nate.com",
                "role": "ADMIN"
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
            "pageSize": 10,
            "paged": true,
            "unpaged": false
        },
        "last": true,
        "totalPages": 1,
        "totalElements": 1,
        "size": 10,
        "sort": {
            "empty": false,
            "sorted": true,
            "unsorted": false
        },
        "number": 0,
        "first": true,
        "numberOfElements": 1,
        "empty": false
    }
}
```

