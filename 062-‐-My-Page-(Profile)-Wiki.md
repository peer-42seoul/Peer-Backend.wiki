## 프로필 모듈(마이 페이지) 아키텍처 문서
### 목차
1. 비즈니스 요구사항
2. 아키텍처 설계
3. API 엔드포인트 설계
4. 다른 모듈과 상호작용 포인트
5. 모델 수정 사항

## 비즈니스 요구사항
### 목적 
- 사용자의 개인정보와 프로필, 알람, 관심 리스트를 관리한다.

### 요구사항
#### 기능명세
- 개인정보 페이지
  - 개인정보(실명, 이메일, 지역, 소속)를 조회할 수 있다.
  - 비밀번호를 수정할 수 있다.
  - 42인증을 진행할 수 있다.
- 프로필 페이지
  - 프로필 정보(프로필 이미지, 닉네임, 소속집단, 이메일, 자기소개)와 링크(링크 제목, 링크 URL)를 조회할 수 있다.
  - 닉네임 중복을 확인한다.
  - 프로필 정보(프로필 이미지, 닉네임, 자기소개)를 수정할 수 있다.
    - 자기소개는 영문기준 300자, 한글기준 150자이다.
<!-- - 홈페이지 설정 페이지
  - 푸쉬 알람과 이메일 알람을 설정할 수 있다.
  - 등록된 알람 키워드 목록을 조회, 등록, 수정, 삭제할 수 있다.
- 관심 리스트 페이지
  - 관심 리스트를 조회, 등록, 삭제할 수 있다. -->

#### 성능명세
- -

## 아키텍처 설계
### 모듈 구성
1. Controller : HTTP 요청을 처리한다.
    - ProfileImageController : 프로필 이미지와 관련된 요청들을 처리한다.
    - PersonalInfoController : 개인정보
    - ProfileController : 프로필
    - AlarmController : 알람 키워드
    - InterestedProjectController : 관심있는 리스트
2. Service : 비즈니스 로직 수행
    - ProfileImageService : 프로필 이미지조회, 등록, 수정, 삭제와 초기화, 다운로드
    - PersonalInfoService : 개인정보조회, 42인증, 비밀번호 수정
    - ProfileService : 프로필 조회, 닉네임 수정, 닉네임 중복 확인, 프로필 이미지 수정, 자기소개 수정, 링크 수정
    - AlarmService : 알람 키워드조회, 등록, 삭제
    - InterestedProjectService : 관심있는 리스트 조회, 등록, 삭제
3. Repository : 데이터 저장소와 상호작용을 담당한다.
    - UserRepository : 프로필 이미지와 개인정보
    - UserLinkRepository : 링크
    - UserPushKeywordRepository : 알람 키워드
    - InterestedProjectRepository : 관심있는 리스트

### 데이터 모델
<!-- ([ERD](https://www.erdcloud.com/d/yqbfZECmy5qipmPgj) 참고) -->
1. User : 사용자에 대한 정보가 저장되는 데이터베이스
    - id : 사용자에 대한 고유 식별자(Long)
    - password : 사용자가 등록한 비밀번호로, 암호화되어 저장(String)
    - name : 사용자의 실명(String)
    - email : 사용자의 E-mail(String)
    - nickname : 사용자의 닉네임(String)
    - isAlarm : 사용자가 설정한 알람(Alarm)
    - address : 사용자가 설정한 지역(String)
    - imageUrl : 사용자가 등록한 프로필 이미지
    - certification : 사용자 본인 인증 여부(boolean)
    - association : 사용자의 소속(String)
    - introducte : 사용자의 자기소개(String)
    - peerLevel : 사용자의 피어 레벨(Long)
    - representAchievement : 사용자의 대표업적(String)
    - userPushKeywords : 사용자가 등록한 알람 키워드(List-UserPushKeyword)
    - PeerOperation : 42 서울에 대한 정보들(PeerOperation) 
    - userAchievements : 사용자가 달성한 업적(List-UserAchievement)
    - userLinks : 사용자가 등록한 소개 링크(List-UserLink)
    - teamUsers : 사용자가 속한 팀(List-TeamUser)
    - interestedProjects : 사용자가 등록한 관심 프로젝트/스터디 목록(List- InterestedProject)
2. UserLink : 사용자가 등록한 링크들이 저장되는 데이터베이스
    - id : 사용자가 등록한 링크에 대한 고유 식별자(Long)
    - userId : 해당 링크를 등록한 사용자(User)
    - link : 링크 주소(String)
    - linkName : 링크 이름(String)
3. UserPushKeyword : 사용자가 등록한 알람 키워드들이 저장되는 데이터베이스
    - id : 사용자가 등록한 알람 키워드에 대한 고유 식별자(Long)
    - userId : 해당 알람 키워드를 등록한 사용자(User)
    - keyword : 키워드의 내용(String)
4. InterestedProject : 사용자가 등록한 관심있는 리스트가 저장되는 데이터베이스
    - userId : 관심 리스트를 등록한 사용자(User)
    - teamId : 사용자가 등록한 관심있는 리스트(Team)

### 에러 처리 전략
- -

## API 엔드포인트 설계
* HTTP 헤더에 JWT 토큰을 추가해서 전달해 주셔야합니다. 해당 토큰을 이용해서 사용자를 찾아 CRUD를 진행합니다.
1. 개인정보 조회 : `GET` /info
2. 42 인증 : `GET` /info/42
3. 비밀번호 수정 : `PUT` /info/password
4. 프로필 조회 : `GET` /profile
5. 프로필 수정 : `PUT` /profile/introduction/edit
6. 닉네임 중복확인 : `POST` /profile/introduction/nickname/check
9. 링크 수정 : `PUT` /profile/link
<!-- 10. 알람 설정 : `POST` /alarm/{userId}
11. 알람 키워드 조회 : `GET` /alarm-keyword/{userId}
12. 알람 키워드 등록 : `POST` /alarm-keyword/{userId}
13. 알람 키워드 삭제 : `DELETE` /alarm-keyword/{userId}
14. 관심 리스트 조회 : `GET` /list/{userId}
15. 관심 리스트 등록 : `POST` /list/{userId}
16. 관심 리스트 삭제 : `DELETE` /list{userId} -->

## 다른 모듈과 상호작용 포인트
- - 

## 모델 수정사항
1. User
- String userId 삭제 : 로그인 시 사용할 아이디는 email로 대체]
- String phone 삭제
- List<UserPushKeyword> userPushKeywords 삭제 : String keywordAlarm으로 대체 
- List<InterestedProject> InterestedProjects 삭제 : List<RecruitFavorite> RecruitFavorites 로 대체