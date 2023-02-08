# 용어정리



# 공통조건


 1. 가게(Store)는 회원가입 후 등록
 2. 회원 탈퇴는 로그인 상태에서만 가능
 3. 회원의 정보수정은 제한적으로 가능함.
 4. 로그인에 5회 이상 실패할 시 계정은 잠금상태가 됨.
 5. 잃어버린 회원의 아이디와 비밀번호를 찾을 수 있음.



# 0. 회원가입


 * 중복되는 이메일과 아이디, 전화번호는 사용할 수 없음.
    
 중복 조건
  1. 이미 가입이 완료된 이메일
  2. 이미 가입이 완료된 아이디
  3. 이미 가입이 완료된 전화번호

### 회원가입 예시

 url : http://localhost:xxxx/api/members (POST)
 body : `{ "member" : { "email" : "test@test.test", "loginId" : "testId", "pwd" : "test", "birthDate" : "yyyy-MM-dd", "telNo" : "xxx-xxxx-xxxx"}}`

 성공시 상태값 : 200(OK)

# 1. 로그인


 url : http://localhost:xxxx/api/login (POST)
 body : `{"loginInfo" : { "loginId" : "testId", "pwd" : "test"}}`

 성공시 상태값 : 200(OK)

# 2. 로그아웃


> * 로그인한 상태만 로그아웃 가능

 url : http://localhost:xxxx/api/logout (PUT)

# 3. 회원탈퇴


> * 로그인한 상태 또는 관리자만 해당 계정 회원탈퇴 가능

 url : http://localhost:xxxx/api/members/{id} (DELETE)


# 4. 회원정보 수정
 * 로그인한 상태로 해당 계정의 일부 정보를 수정할 수 있음.
 * 수정 가능 목록
  1. 이메일 (재인증 시 수정가능)
  2. 비밀번호
  3. 성명
  4. 생년월일
  5. 전화번호
 
 ### 회원정보 수정 예시

 url : http://localhost:xxxx/api/members/{id} (PUT)
 body : `{ "modified" : {"id" : "0", "pwd" : "test1"}}`

 성공시 상태값 : 200(OK)

# 5. 회원정보 조회
 * 로그인한 상태의 회원은 자신의 정보를 조회할 수 있음.
 * 조회 가능 목록
  1. 이메일
  2. 로그인 아이디
  3. 마지막 비밀번호 변경일
  4. 업체
  5. 회원등급
  6. 성명
  7. 생년월일
  8. 전화번호

### 회원정보 조회 예시

 url : http://localhost:xxxx/api/members (GET)
 response-JSON : `[{ "memberInfo" : {"email" : "test@test.com", "loginId" : "testId", "lastModifiedPwdDate" : "yyyy-MM-dd", "level" : "NORMAL",
                    "name" : "testName", "birthDate" : "yyyy-MM-dd", "telNo" : "xxx-xxxx-xxxx"}, "storeInfo" : {"CRN" : "xxx-xx-xxxxx", 
                     "address" : "대전광역시 동구 가양동 우암로 352-21", "storeTelNo" : "xxx-xxx-xxxx", "openTime" : "hh:mm", "closeTime : "hh:mm"} }]`

 성공시 상태값 : 200(OK)

# 6. 아이디 찾기
 * 아이디를 잊어버린 회원은 가입에 사용한 이메일을 통해 잊어버린 아이디를 찾을 수 있음.
 * 요청 시 등록된 이메일을 통해 해당 로그인 아이디를 전송.

### 아이디 찾기 예시

 url : http://localhost:xxxx/api/lost/id (POST)
 body : `{ "targetInfo" : {"email" : "test@test.com"}}`

 성공시 상태값 : 200(OK)

# 7. 비밀번호 찾기
 * 비밀번호를 잊어버린 회원은 가입에 사용한 이메일과 로그인 아이디를 통해 잊어버린 아이디를 찾을 수 있음.
 * 요청 시 등록된 이메일을 통해 이메일을 전송. 링크를 클릭 시 비밀번호를 생년월일로 초기화

### 아이디 찾기 예시

 url : http://localhost:xxxx/api/lost/pwd (POST)
 body : `{ "targetInfo" : {"email" : "test@test.com", "loginId" : "testId"}}`

 성공시 상태값 : 200(OK)