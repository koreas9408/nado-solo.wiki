# REST API 명세서

## Users API
사용자 조회, 생성, 수정, 삭제 기능을 제공합니다.
|API 명|설명|
|---|---|
|사용자 조회|사용자를 조회합니다.|
|사용자 생성|사용자를 생성합니다.|
|사용자 수정|사용자의 정보를 수정합니다.|
|사용자 삭제|사용자를 삭제 합니다.|
### 사용자 생성
사용자를 생성합니다.
### Request
#### Request Syntax
```
curl -X POST https://{SERVER_URL}/api/users \
  -H "Content-Type: application/json" \
  -d '{ \
      	"name": "이름", \
        "email": "이메일" \
        "password": "비밀번호" \
        "birthDay": "생년월일" \
        "gender": "성별" \
      }'
```
### Response
#### Response Syntax
```
{
    "result": "success",
    "userId": 1
}
```
### 사용자 조회
사용자를 조회합니다.
### Request
#### Request Syntax
```
curl -X GET https://{SERVER_URL}/api/users/{id} 
```
### Response
#### Response Syntax
```
{
    "name": "이름",
    "email": "이메일",
    "birthDay: "생년월일",
    "gender" "성별"
}
```
### 사용자 수정
사용자 정보를 수정 합니다.
### Request
#### Request Syntax
```
curl -X PUT https://{SERVER_URL}/api/users/{id} \
  -H "Content-Type: application/json" \
  -d '{ \
      	"name": "이름", \
        "email": "이메일" \
        "password": "비밀번호" \
        "birthDay": "생년월일" \
        "gender": "성별" \
      }'
```
### Response
#### Response Syntax
```
{
    "result": "success"
}
```
### 사용자 삭제
사용자 정보를 삭제 합니다.
### Request
#### Request Syntax
```
curl -X DELETE https://{SERVER_URL}/api/users/{id} \
  -H "Content-Type: application/json"
```
### Response
#### Response Syntax
```
{
    "result": "success"
}
```
## Swipes API
스와이프 조회, 생성, 수정, 삭제 기능을 제공합니다.
|API 명|설명|
|---|---|
|스와이프 조회|사용자의 스와이프 목록을 조회합니다.|
|스와이프 생성|사용자의 스와이프 정보를 생성합니다.|
|스와이프 수정|사용자의 스와이프 정보를 수정합니다.|
|스와이프 삭제|사용자의 스와이프 정보를 삭제합니다.|
### 스와이프 생성
스와이프를 생성합니다.
### Request
#### Request Syntax
```
curl -X POST https://{SERVER_URL}/api/swipes \
  -H "Content-Type: application/json" \
  -d '{ \
      	"swiperId": 1, \
        "swipedId": 2, \
        "direction": "LIKE", \
        "isSuperLike": true \
      }'
```
### Response
#### Response Syntax
```
{
    "result": "success",
    "swipeId": 1
}
```
### 스와이프 조회
스와이프를 조회합니다.
### Request
#### Request Syntax
```
curl -X GET https://{SERVER_URL}/api/swipes/{id} 
```
### Response
#### Response Syntax
```
{
    "swipeId": 1,
    "swiperId": 1,
    "swipedId": 2,
    "direction": "LIKE",
    "isSuperLike": true
}
```
### 스와이프 수정
스와이프 정보를 수정 합니다.
### Request
#### Request Syntax
```
curl -X PUT https://{SERVER_URL}/api/swipes/{id} \
  -H "Content-Type: application/json" \
  -d '{ \
      	"swiperId": 1, \
        "swipedId": 2, \
        "direction": "DISLIKE" \
        "isSuperLike": false \
      }'
```
### Response
#### Response Syntax
```
{
    "result": "success"
}
```
### 스와이프 삭제
스와이프 정보를 삭제 합니다.
### Request
#### Request Syntax
```
curl -X DELETE https://{SERVER_URL}/api/swipes/{id} \
  -H "Content-Type: application/json"
```
### Response
#### Response Syntax
```
{
    "result": "success"
}
```
## Matches API
매치 조회, 생성, 수정, 삭제 기능을 제공합니다.
|API 명|설명|
|---|---|
|매치 조회|사용자의 매치 목록을 조회합니다.|
|매치 생성|사용자의 매치 정보를 생성합니다.|
|매치 수정|사용자의 매치 정보를 수정합니다.|
|매치 삭제|사용자의 매치 정보를 삭제합니다.|
### 매치 생성
매치를 생성합니다.
### Request
#### Request Syntax
```
curl -X POST https://{SERVER_URL}/api/matches \
  -H "Content-Type: application/json" \
  -d '{ \
      	"userId01": 1, \
        "userId02": 2, \
      }'
```
### Response
#### Response Syntax
```
{
    "result": "success",
    "matchId": 1
}
```
### 매치 조회
매치를 조회합니다.
### Request
#### Request Syntax
```
curl -X GET https://{SERVER_URL}/api/matches/{id} 
```
### Response
#### Response Syntax
```
{
    "userId01": 1,
    "userId02": 1,
    "createdAt": "2025-03-11 19:21:22",
    "updatedAt": "2025-03-11 19:25:25"
}
```
### 매치 수정
매치 정보를 수정 합니다.
### Request
#### Request Syntax
```
curl -X PUT https://{SERVER_URL}/api/matches/{id} \
  -H "Content-Type: application/json" \
  -d '{ \
      	"userId01": 1, \
        "userId02": 2, \
      }'
```
### Response
#### Response Syntax
```
{
    "result": "success"
}
```
### 매치 삭제
매치 정보를 삭제 합니다.
### Request
#### Request Syntax
```
curl -X DELETE https://{SERVER_URL}/api/matches/{id} \
  -H "Content-Type: application/json"
```
### Response
#### Response Syntax
```
{
    "result": "success"
}
```

