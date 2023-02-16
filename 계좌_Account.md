# Account Entity Business Rule Page

## 1. 테이블 정의서

### ACCOUNT
|순번|컬럼명|PK|FK|NotNull|타입|Auto Increment|Default|Description|
|---|---|---|---|---|---|---|---|---|
|1|ID|O||O|BIGINT|O||계좌 기본 ID값|
|2|USER_ID|||O|VARCHAR(255)|||계좌 주인의 회원ID값|
|3|AMOUNT|||O|BIGINT||0|계좌의 잔액|

### ACCOUNT_HISTORY
|순번|컬럼명|PK|FK|NotNull|타입|Auto Increment|Default|Description|
|---|---|---|---|---|---|---|---|---|
|1|ACCOUNT_ID|O|O|O|BIGINT|O||계좌 기본 ID값|
|2|TRADE_DATE|O||O|DATE|||거래일자(YYYYMMDD)|
|3|SERIAL_NUMBER|O||O|BIGINT|||순번값|
|4|TRADE_TIME|||O|DATE|||거래일시|
|5|AMOUNT|||O|VARCHAR(255)||0|거래금액|
|6|TRADE_TYPE|||O|VARCHAR|||거래유형(입금/출금)|

## 2. 주요기능 API

### 1. 계좌정보조회 API
- 설명 : 뱅킹서비스의 회원이 본인의 계좌정보를 조회하는 API입니다.

- url : GET /members/{id}/accounts
- 입력 : 

|이름|타입|Description|필수여부|
|---|---|---|---|

- 출력 : 
200 OK

|이름|타입|Description|필수여부|
|---|---|---|---|
|accountInfos|List\<AccountInfo\>|AccountInfo={accountId, amount}|O|

- 에러 : 
1. 서버 오류 : 500 Internal Server Error / 서버 오류가 발생했습니다.

### 2. 송금하기 API
- 설명 : 뱅킹서비스의 회원이 친구에게 계좌이체를 요청하는 기능입니다. 

- url : POST /trade
- 입력 : 

|이름|타입|Description|필수여부|
|---|---|---|---|
|sendUserId|String|유저ID|O|
|receiveUserId|String|비밀번호|O|
|amount|String|유저명|O|

- 출력 : 
201 OK

|이름|타입|Description|필수여부|
|---|---|---|---|
|userId|Long|생성된회원의 ID값|O|

- 에러 : 
1. 아이디 중복 오류 : 409 Conflict / 입력하신 로그인 ID가 이미 존재합니다.
2. 서버 오류 : 500 Internal Server Error / 서버 오류가 발생했습니다.