본 문서는 User 데이터를 사용하기 위한 REST API 문서입니다.

## getProfile
- 대상 유저의 정보를 가져온다.
- http method : GET
- Request
  - URL : .../users/{id}
    - id : 대상 UUID
  - Query : None
- Response
  - ...

## getOthers
- 대상 유저를 제외한 나머지 유저들의 정보를 가져온다.
- http method : GET
- Request
  - URL : .../users
  - Query
    - except : 제외 대상 UUID
- Response
  - ...

## registerUser
- 유저를 새로 등록한다.
- http method : POST
- Request
  - URL : .../users
  - Body
    - id : 유저 UUID
    - name : 유저 이름
- Response
  - ...

## updateDeviceToken
- 대상 유저의 디바이스 토큰을 변경한다.
- http method : POST (본래 PUT이 정석이지만 device token등의 길이가 긴 관계로 관련 제약이 없는 POST를 사용합니다.)
- Request
  - URL : .../users/{id}
  - Query
    - token : 변경 토큰
- Response
  - ...

## updateUserName
- 대상 유저의 이름을 변경한다.
- http method : POST
- Request
  - URL : .../users/{id}
  - Query
    - name : 변경 이름
- Response
  - ...