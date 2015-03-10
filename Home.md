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
* 유저 [@User](https://github.com/ljbum/HTHDocs/wiki#user)
* 프로필 [@Profile](https://github.com/ljbum/HTHDocs/wiki#profile)
* 어른 아이 매칭 [@Matching](https://github.com/ljbum/HTHDocs/wiki#matching)
* 쪽지 보내기 + 쪽지 평가 [@Message](https://github.com/ljbum/HTHDocs/wiki#message)

## More Functions (If possible)
* 블로그
* 이미지 서버
* 알림
* 유저(or 프로필) 좋아요 기능
* 유저 간 관계 형성(친구)

## @User
### Process

### Structure
#### Model & Table: 'User'
##### Table
column | type | example | etc
--- | --- | --- | ---
id | String | | PK
name | String | '' | 
email | String | '' | 
passwordHash | String | '' | Bcrypt
created_at | Date | | nested already
modified_at | Date
thumbnail | Object
|
webConfig | Object
isVerified | Int | 0, 1 | Premium model
verifiedInfo | Object | 

* 프리미엄 유저
  * 실명 인증 제공
  * 닉네임 직접 설정 (랜덤 부여) 고려
    * 혹은, 닉네임은 아무렇게 설정 가능하고, 추가로 실명(realName) 필드 추가

* verifiedInfo
```
{
phoneNumber:
realName:
address: [?]
}
```

* thumbnail
```
{
url: ''
modified_at:
url_before: ''
}
```

## @Profile
### Process
* 회원가입 > 프로필 작성 (어른 or 아이) > 프로필 작성 완료
* 회원가입 > 홈 접근 > 메세지 조회 > 메세지 작성 > 프로필 작성 > 프로필 작성 완료
* 로그인 > 프로필 작성 (or 추가) > 프로필 작성 완료
* 로그인 > 홈 접근 > 메세지 조회 > 메세지 작성 > 프로필 작성 > 프로필 작성 완료

### Structure
#### Model: 'Profile'

##### Table1
column | type | example | etc
--- | --- | --- | ---
id | String
user_id | FK | '' | Index
type | String | 'experience' or 'interest' | Index
field_id | FK | '' | Index
1@workHistory | Object | [@workHistory] | if 'experience'
1@workYears | Int | 
1@workYesrsFlag | Bool | true or false | is using custom workYears
1@experienceDesc | String
2@interestDesc | String

##### Table2 (Current)
column | type | example | etc
--- | --- | --- | ---
id | String | '' | Primary Key, Index
user_id | FK | '' | NOT NULL
gauge@1 | Float or Int | 0~4, 0.5, 1.5 ... | for MapReduce?, NOT NULL
gauge@2 | Float or Int | 0, 1 | Same as Type, NOT NULL
field_id | FK | '' | NOT NULL
works | Array[Object] | '' | work_id as FK
educations | Array[Object] | '' | education_id as FK
desc | String |
created_at | Date | | nested already
modified_at | Date |
|
thumbnail | Object
tags | Array[Object] | 
```
프로필 객체는 업무 여부와 교육 여부를 모두 가질 수 있음
단, 이 때 유저는 자신이 [어른]에 가까운지 [아이]에 가까운지 지정할 수 있음
지정 방식은 1) 게이지 2) 택일 로 가능
데이터 구조는 링크드인에 가까움
이유는, 어느 어른과 아이도 업무/교육 정보 둘 다를 가질 수 있고
업무 경험이 있어도 배우고자 할 경우 (고졸 취업) 고려
```
* 하나의 field_id 당 한 개의 프로필을 갖는다.
* 한 유저당 n 개의 프로필을 갖는다.
  * 프리미엄 유저는 무제한
  * 유저의 활성 정도에 따라 추가하는 경우 고려
  * 친구 초대시 n개 추가 제공 고려
* field_id는 AutoComplete로 초기 Set 내에서 입력 가능
  * 신규 추가하는 경우, Matching 제외, 검수 후 가능
* works
```
{
work_id: PK
order: Int
created_at: Date
modified_at: Date
status: ['open', 'close', 'deleted']
started_at: Date(Year, Month)
ended_at: Date(Year, Month)
desc: String
}
```
* educations
```
{
education_id: PK
order: Int
created_at: Date
modified_at: Date
status: ['open', 'close', 'deleted']
started_at: Date(Year, Month)
ended_at: Date(Year, Month)
desc: String
}
```
* tags (WIP)
  * 부적절한 태그가 입력되는 경우를 고려, 출력시 tagsValidator(?) 필요할 듯
```
{
tagName: ''
created_at: Date
}
```

### Controller
### View

## @Matching
어른과 아이 매칭을 위한 Process

### Case1 : Gauge[0,1], 어른-아이 Matching Model
#### MapReduce Way(WIP)
* 유저 Profile을 Cron으로 읽은 뒤, Map Reduce(If possible)로 그룹핑해서 Redis Cache로 n Set 만들어 제공, n(<10)마다 갱신

#### Static Way
* 리스트 출력, 사용자는 카테고리 n depth 접근하여 발견
* 리스트 정렬, 필터, 갱신 이슈
* List structure from RedisCache
  * 유저가 recommend / new에 해당하는 n개를 모두 스크롤 하면, 전체 보기 버튼 출력
  * n개는 Cron이 돌 때 변경할 수 있도록 (remaining Cron update-timer) 제공되고, Admin에서 개수 변경 가능
  * recommend 구울 때의 추천 로직 필요
```
[
field_id['의사']: {
gauge[0, '어른'] : {
  totalCount: 3999
  recommend : [{profile}, ...]
  new : [{profile}, ...]
  tags(WIP) : [tag['#tag']:{count, [{profile}, ...]}, ...]
  works(WIP) : [work['name']: {count, [{profile}, ...]}, ...]
}
gauge[1, '아이'] : {
  totalCount: 4111
  recommend : [{profile}, ...]
  new: [{profile}, ...]
  tags(WIP) : [tag['#tag']:{count, [{profile}, ...]}, ...]
  educations(WIP) : [education['name']: {count, [{profile}, ...]}, ...]
}
}, 
field_id['프로그래머']: {

}
]
```
* ListAll Structure from RedisCache
  * 한번에 Cache에 저장 가능한 개수 지정
  * 이 경우, 저장되지 못하는 Profile은 어떻게?
  * Cache Logic
```
ownKey['프로그래머:0'] : [
{profile}, ...
]
ownKey['프로그래머:1'] : [
{profile}, ...
]
```

#### Static+@ Way
* Socket.io를 활용한 비동기적 추천 알림
  * Recommend 어른or아이에서 랜덤 추출해서 Global-Notification 영역에서 출력
  * 이 때, 내가 조회한 Profile을 Cookie or LocalDB를 통해 필터링 하면 좋음

## @Message
어른과 아이 사이의 대화 Process

### Structure
#### Model: 'Message'('MessageDict')

##### Table
column | type | example | etc
--- | --- | --- | ---
id |
user_id | PK | '' | NOT NULL, 생성자 Ref
field_id | PK | '' | NULL, 필드 Ref, 필수는 아님, 존재 시 추후 /[field] 에서 연결 가능
messages | Array[Object]
created_at | Date
modified_at | Date
visibility | 'String' | ['public', 'private'] | Index?
status | 'String' | ['open', 'closed'] | 'deleted'는 History 내에서만 존재

#### Model: 'MessageHistory'
##### Table
column | type | example | desc
--- | --- | --- | ---
id |
user_id | FK | ['', 'admin'] | 
message_id | FK
action | 'String' | ['send', 'delete', ...]
new_status | 'String' | ['open', 'closed', 'deleted']
new_visibility | 'String' | ['public', 'private']
created_at | Date

* 최초 메세지 발송시 MessageDict 생성
* n명 이상의 유저가 messages 작성 가능
* 메세지를 한쪽에서 Close 하는 경우
  * 삭제 주체와 객체 모두 [Tab:Closed]에서 해당 메세지를 보아야 함
  * 'Closed' 된 상태에서 메시지를 발송하면 발송주체에 의해 History에 남는다 ('send', status null)
  * 해당 메세지에 응답이 발생하면 다시 'Open'으로 변경되고 양쪽 모두 [Tab:Open]으로 이동
  * 이 때, Global-notification History를 통해서 알려주어야 함
* Private > Public은 가능하나 그 반대는 불가능
* Delete Policy
  * If 'public' : 생성자만 'Closed'로 변경가능, 대화에 참여한 사람들만 [Tab:Closed]에서 열람 가능, 참여자가 삭제하는 경우 History에 남은 기록을 기준으로 [Tab:Closed] 내에서 출력 여부 결정
  * If 'private'
    * 생성자, Target 공통 : Quit 액션 이후, 즉 [Tab:Closed]에서만 삭제 가능. 삭제시 자신의 목록에서 사라지며 복구 불가. 상대방은 Closed 상태로 유지되며 상대의 삭제여부는 열람 불가. 이 때, 다시 메세지를 주고 받으며 'Open'으로 Dict 상태가 바뀌어도 이미 삭제된 대화는 복구 불가.
* 양방향성, 어른도 메세지를 작성 가능하게 할 것인가?
* Deleted message dict를 얼만큼 보관해야 하는가?
  * 모두 삭제한 경우, 삭제 이관 가능한 상태로 변경하고 n 일 후 분리된 하드로 옮김
* 메시지의 휘발성 여부

# Product v0.2.0
## Main Functions (WIP)
* Reputation Engine
* Field / Works / Education Page (Board)

# Product v1.0.0
## Main Functions (WIP)
* 프리미엄 기능
* Chat 기능 (서버 내 저장되지 않는 메세지)


# ETC
## 참고할 Service & Url
* StackOverflow : profile & badge model
* LinkedIn