# Schedule
Date | Desc | Etc
---- | ---- | ----
2015.03.16~18 | 교육 | 
2015.03.18 | 면접 |
2015.04.00 | 최종 선별
2015.04.00 | 계약 체결
2015.05.03 | 1차 베타 테스트 | 교생 실습
2015.00.00 | 우수팀 해외 연수

# MVP Targeting
## Best
* [최종 선별] 이전 [@v0.1.0](https://github.com/ljbum/HTHDocs/wiki#product-v010)
* [1차 베타 테스트] 이전 [@v0.2.0](https://github.com/ljbum/HTHDocs/wiki#product-v020)
* [해외 연수] 이전 [@v1.0.0](https://github.com/ljbum/HTHDocs/wiki#product-v100)

## Normal
* [최종 선별] Skip
* [1차 베타 테스트] 이전 [@v0.1.0](https://github.com/ljbum/HTHDocs/wiki#product-v010)

# Product v0.1.0
## Main Functions
* 프로필 [@Profile](https://github.com/ljbum/HTHDocs/wiki#profile)
* 어른 아이 매칭 [@Matching](https://github.com/ljbum/HTHDocs/wiki#matching)
* 쪽지 보내기 [@StaticMessage](https://github.com/ljbum/HTHDocs/wiki#staticmessage)

## More Functions (If possible)
* 블로그
* 이미지 서버
* 알림

## @Profile
### Process
* 회원가입 > 프로필 작성 (어른 or 아이) > 프로필 작성 완료
* 회원가입 > 홈 접근 > 메세지 조회 > 메세지 작성 > 프로필 작성 > 프로필 작성 완료
* 로그인 > 프로필 작성 (or 추가) > 프로필 작성 완료
* 로그인 > 홈 접근 > 메세지 조회 > 메세지 작성 > 프로필 작성 > 프로필 작성 완료

### Structure
* Table: 'Profile'

column | type | example | etc
--- | --- | --- | ---
id | String
user_id | FK
type | String | 'experience' or 'interest' | Index
field_id | FK
workHistory | Object | [@workHistory] | if 'experience'
workYears | Int | 
workYesrsFlag | Bool | true or false | is using custom workYears




* Controller
* View



## @Matching
어른과 아이 매칭을 위한 Process

## @StaticMessage
어른과 아이 사이의 대화 Process


# Product v0.2.0
## Main Functions
* Reputation Engine

# Product v1.0.0
## Main Functions
* 프리미엄 기능