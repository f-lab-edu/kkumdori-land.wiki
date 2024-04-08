# 전체 도메인 (api)
## 유저 (user)
### 유저 프로필 조회(:userId)
- path
    - GET:/api/user/:userId
- description
    - 유저의 프로필을 조회합니다.
- request
    ```javascript
    // with/without authorization header
    // query: {}
    ```
- response
    ```javascript
    // 200
    UserProfile {
        "nickname": "string",
        "isFriend": "boolean"
    }
    ```
### 회원 가입(signUp)
- path
    - POST:/api/user/signUp
- description
    - 회원가입에 사용합니다.
- request
    ```javascript
    body: {
        "email": "string",
        "password": "string",
        "nickname": "nickname"
    }
    ```
- response
    ```javascript
    // 204
    no content
    ```
### 로그인(login)
- path
    - POST:/api/user/login
- request
    ```javascript
    body: {
        "email": "string",
        "password": "string",
    }
    ```
- response
    ```javascript
    // 204
    // header에 authorization header
    no content
    ```
### 로그아웃(logout)
- path
    - POST:/api/user/logout
- request
    ```javascript
    // with authorization header
    ```
- response
    ```javascript
    // 204
    no content
    ```
### 회원 탈퇴(signout)
- path
    - POST:/api/user/signOut
- request
    ```javascript
    body: {
        "email": "string",
        "password": "string",
    }
    ```
- response
    ```javascript
    // 204
    no content
    ```
### 친구 신청 (requestFriend)
- path
    - POST:/api/user/requestFriend
- description
    - 친구 신청을 합니다.
- request
    ```javascript
    // with authorization header
    body: {
        "requestUserId": "number"
    }
    ```
- response
    ```javascript
    // 204
    no content
    ```
### 친구 신청 응답(respondFriend)
- path
    - POST:/api/user/respondFriend/:requestId
- description
- request
    ```javascript
    body: {
        "acceptance": "boolean"
    }
    ```
- response
    ```javascript
    // 204
    no content
    ```
## 피드(feed)
### 피드 생성
- path
    - POST:/api/feed
- request
    ```javascript
    // with authorization header
    body: {
        "contentText": "string"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number",
        "contents": {
            "contentText": "string"
        }
    }
    ```
### 피드 조회
- path
    - GET:/api/feed
- description
    - 자신의 피드 리스트를 조회합니다.
- request
    ```javascript
    // with authorization header
    Query: {
        "page": "number",
        "size": "number"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number",
        "contents": {
            "contentText": "string"
        }
    }
    ```
### 피드 수정(:feedId)
- path
    - PATCH:/api/feed/:feedId
- description
    - 자신의 피드 리스트를 조회합니다.
- request
    ```javascript
    // with authorization header
    body: {
        "contentText": "string"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number",
        "contents": {
            "contentText": "string"
        }
    }[]
    ```
### 피드 삭제(:feedId)
- path
    - DELETE:/api/feed/:feedId
- description
    - 자신의 피드를 삭제합니다.
- request
    ```javascript
    // with authorization header
    ```
- response
    ```javascript
    // 204
    no content
    ```
## 꿈(dream)
### 꿈 생성
- path
    - POST:/api/dream
- request
    ```javascript
    // with authorization header
    {
        "description": "string",
        "destination": "string",
        "dueDate": "time string"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number"
    }
    ```
### 꿈 수정(:dreamId)
- path
    - PATCH:/api/dream/:dreamId
- description
    - 자신의 피드 리스트를 조회합니다.
- request
    ```javascript
    // with authorization header
    {
        "description": "string",
        "destination": "string",
        "dueDate": "time string"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number",
        "description": "string",
        "destination": "string",
        "dueDate": "time string"
    }
    ```
### 꿈 삭제(:dreamId)
- path
    - DELETE:/api/dream/:dreamId
- request
    ```javascript
    // with authorization header
    ```
- response
    ```javascript
    // 204
    no contents
    ```
### 꿈 조회
- path
    - GET:/api/dream
- request
    ```javascript
    // with authorization header
    Query: {
        "page": "number",
        "size": "number"
    }
    ```
- response
    ```javascript
    // 200
    [{
        "id": "number",
        "description": "string",
        "destination": "string",
        "dueDate": "time string"
    }]
    ```
### 꿈 상세조회(:dreamId)
- path
    - GET:/api/dream/:dreamId
- request
    ```javascript
    // with authorization header
    ```
- response
    ```javascript
    // 200
    {
        "id": "number",
        "description": "string",
        "destination": "string",
        "dueDate": "time string"
    }
    ```
### 마일스톤 생성(mileStone)
- path
    - POST:/api/dream/:dreamId/mileStone
- request
    ```javascript
    // with authorization header
    body: {
        "dueDate": "date string",
        "description": "string",
        "totalScoreToEarn": "number",
        "minimumStepSize": "number"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number"
    }
    ```
### 마일스톤 수정(mileStone/:mileStoneId)
- path
    - PATCH:/api/dream/:dreamId/mileStone/:mileStoneId
- request
    ```javascript
    // with authorization header
    body: {
        "dueDate": "date string",
        "description": "string",
        "totalScoreToEarn": "number",
        "minimumStepSize": "number"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number",
        "description": "string",
        "destination": "string",
        "dueDate": "time string"
    }
    ```
### 마일스톤 삭제(mileStone/:mileStoneId)
- path
    - GET:/api/dream/:dreamId/mileStone/:mileStoneId
- request
    ```javascript
    // with authorization header
    ```
- response
    ```javascript
    // 204
    no content
    ```
### 하루기록 생성(mileStone/:mileStoneId/dailyHistory)
- path
    - GET:/api/dream/:dreamId/mileStone/:mileStoneId/dailyHistory
- request
    ```javascript
    // with authorization header
    {
        "contentText": "string",
        "stepSize": "number"
    }
    ```
- response
    ```javascript
    // 200
    {
        "id": "number"
    }
    ```