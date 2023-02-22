# Member Entity Business Rule Page

## 1. 테이블 정의서

### MEMBER
|순번|컬럼명|PK|FK|NotNull|타입|Auto Increment|Default|Description|
|---|---|---|---|---|---|---|---|---|
|**1**|**ID**|**O**||**O**|**BIGINT**|**O**||**회원 기본 ID값**|
|2|NAME|||O|VARCHAR(255)|||회원명|
|3|LOGIN_ID|||O|VARCHAR(255)|||회원 로그인 ID|

### MEMBER_PASSWORD
|순번|컬럼명|PK|FK|NotNull|타입|Auto Increment|Default|Description|
|---|---|---|---|---|---|---|---|---|
|**1**|**ID**|**O**||**O**|**BIGINT**|**O**||**회원의 패스워드 기본 ID값**|
|2|USER_ID||O|O|BIGINT|||회원 ID|
|3|SERIAL_NUMBER|||O|BIGINT|||순번값|
|4|HASH_VALUE|||O|VARCHAR(255)|||패스워드 해시 변환값|

### FRIEND
|순번|컬럼명|PK|FK|NotNull|타입|Auto Increment|Default|Description|
|---|---|---|---|---|---|---|---|---|
|**1**|**ID**|**O**||**O**|**BIGINT**|**O**||**기본 ID값**|
|2|USER_ID||O|O|BIGINT|||회원의 기본 ID값|
|3|FRIEND_ID||O|O|BIGINT|||친구 ID|
|4|NICKNAME||||VARCHAR(255)|||친구 별명|

## 2. 주요기능 API

### 1. 회원가입 API
- 설명 : 사용자가 뱅킹서비스를 사용하기 위해 회원으로 가입하는 API입니다. 
로그인 ID 중복여부를 체크하고, 정상적인 경우 비밀번호를 암호화한 값을 저장해 정상응답처리합니다.
- url : POST /members
- 입력 : 

|이름|타입|Description|필수여부|
|---|---|---|---|
|loginId|String|로그인ID|O|
|password|String|비밀번호|O|
|userName|String|유저명|O|

- 출력 : 
201 CREATED

|이름|타입|Description|필수여부|
|---|---|---|---|
|id|Long|생성된회원의 ID값|O|
|loginId|String|로그인ID||
|userName|String|유저명||

- 에러 : 
1. 아이디 중복 오류 : 409 Conflict / 입력하신 로그인 ID가 이미 존재합니다.
2. 서버 오류 : 500 Internal Server Error / 서버 오류가 발생했습니다.

### 2. 친구등록 API
- 설명 : 뱅킹서비스 회원이 다른 회원을 친구로 등록하는 API입니다.

- url : POST /members/{id}/friends
- 입력 : 

|이름|타입|Description|필수여부|
|---|---|---|---|
|friendId|Long|친구ID|O|
|nickname|String|친구별명||

- 출력 : 
201 CREATED

|이름|타입|Description|필수여부|
|---|---|---|---|
|userId|Long|생성된회원의 ID값|O|

- 에러 : 
1. 아이디 오류 : 404 Not Found / 입력하신 ID의 회원이 존재하지 않습니다.
2. 서버 오류 : 500 Internal Server Error / 서버 오류가 발생했습니다.

### 3. 친구목록조회 API
- 설명 : 뱅킹서비스 회원이 등록한 친구 목록을 조회하는 API입니다.

- url : GET /members/{id}/friends
- 입력 : 

|이름|타입|Description|필수여부|
|---|---|---|---|
|friendId|Long|친구ID; 입력시 해당 ID의 친구정보만 조회함.||

- 출력 : 
200 OK

|이름|타입|Description|필수여부|
|---|---|---|---|
|friendInfos|List\<FriendInfo\>|FriendInfo = {friendId, nickname}|O|

- 에러 : 
1. 대상없음 : 404 Not Found / 회원의 친구목록이 존재하지 않습니다.
2. 서버 오류 : 500 Internal Server Error / 서버 오류가 발생했습니다.