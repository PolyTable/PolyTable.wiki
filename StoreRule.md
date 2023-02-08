# 용어정리

 * 업체의 소유주(Owner)는 회원가입 된 회원(Member)를 의미함.
 > 소유주(Owner) == 회원(Member)
 * CRN(Company Registration Number)은 사업자등록번호를 의미함.

# 공통조건


 1. 가게(Store)는 로그인 상태에서 등록 가능하며 절차에 따라 등록된 가게는 자동적으로 로그인 상태의 계정에 귀속됨.
 2. 이미 등록이 진행된 가게는 중복으로 등록될 수 없음. 즉, 하나의 가게를 다계정에 등록하는 것은 불가능
 3. 사업자등록증의 진위여부 확인은 *다음의 공공데이터 API 를 통해 진행될 예정이나 현재 제작의 목적이 실질적 서비스가 아닌
    관계로 핵심 로직은 살려두되 운영환경 테스트 등을 위해 실제 작동하는 로직은 더미데이터를 사용 할 수 있도록 API를 사용하지 않는 로직으로 대체함.
    * 공공데이터 API : https://www.data.go.kr/data/15081808/openapi.do



# 0. 업체 등록

 * 중복되는 사업자등록번호는 사용할 수 없음.
    
 중복 조건
  1. 이미 등록이 완료된 사업자등록번호

### 업체 등록 예시

 url : http://localhost:xxxx/api/stores (POST)
 
 body : `{ "storeInfo" : {"CRN" : "xxx-xx-xxxxx", "storeTelNo" : "xxx-xxx-xxxx", "openTime" : "hh:mm", "closeTime" : "hh:mm"}}`

 성공시 상태값 : 200(OK)
 
 필수 입력 데이터가 존재하지 않거나(null) 조회한 사업자와 계정의 정보가 맞지 않을 경우 400(BAD REQUEST) 반환


# 1. 업체 수정

 * 업종변경,매각 또는 운영정책 변경 등으로 인해 교체된 정보를 반영할 수 있음.
   단, 업체 자체의 변경은 사업자등록번호를 통한 재인증 후 반영되며
   현재 1계정 1업체를 원칙으로 하기 때문에 업체를 수정하는 경우 이 전의 업체는 삭제 처리됨.
 
 * 수정 가능 목록
   1. 사업자등록번호 (소유주 성명, 사업장 소재지, 상호명)
   2. 업체 전화번호
   3. 업체 영업 시작시간
   4. 업체 영업 종료시간

### 업체 수정 예시

 url : http://localhost:xxxx/api/stores (PUT)
 
 body : `{ "storeInfo" : {"CRN" : "xxx-xx-xxxxx", "storeTelNo" : "xxx-xxx-xxxx", "openTime" : "hh:mm", "closeTime" : "hh:mm"}}`

 성공시 상태값 : 200(OK)
 
 CRN = null 또는 기존과 동일한 경우 기타 정보만 해당 업체에 반영.


# 2. 업체 삭제

 * 로그인 중인 계정의 업체 폐업으로 인한 업체 삭제가 가능함.

### 업체 삭제 예시

 url : http://localhost:xxxx/api/stores (DELETE)
 성공시 상태값 : 200(OK)

# 3. 업체 정보 조회
 
 * 로그인 중인 계정의 업체 정보에 대해 확인할 수 있음.

 * 조회 가능 정보
  1. 사업자등록번호
  2. 소유주 성명
  3. 사업체 소재지
  4. 업체 전화번호
  5. 영업 시작시간
  6. 영업 종료시간

### 업체 정보 조회 예시

 url : http://localhost:xxxx/api/stores (GET)

 response-JSON : `[{ "CRNInfo" : {"CRN" : "xxx-xx-xxxxx", "ownerName" : "XXX", "address" : "대전광역시 동구 가양동 우암로 352-21"} , 
                     "storeInfo" : { "storeTelNo" : "xxx-xxx-xxxx" ,"openTime" : "hh:mm", "closeTime" : "hh:mm" } }]`
 
 성공시 상태값 : 200(OK)