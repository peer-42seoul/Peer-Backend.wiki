## 프로필 모듈(마이 페이지) 아키텍처 문서
### 목차
1. 비즈니스 요구사항
2. 아키텍처 설계
3. API 엔드포인트 설계
4. 다른 모듈과 상호작용 포인트

## 비즈니스 요구사항
### 목적 
- 사용자의 개인정보와 프로필, 알람, 관심 리스트를 관리한다.

### 요구사항
#### 기능명세
- 개인정보 페이지
  - 개인정보(이름, email, 지역, 42인증 여부)를 조회할 수 있다.
  - 비밀번호를 수정할 수 있다.
  - 42인증을 진행할 수 있다.
- 프로필 페이지
  - 프로필 소개(프로필 이미지, 닉네임, 소속집단, 이메일, 자기소개)와 링크(링크 제목, 링크 URL)를 조회할 수 있다.
  - 닉네임을 수정할 수 있다.
  - 수정할 닉네임을 중복체크를 진행할 수 있다.
  - 프로필 이미지를 수정할 수 있다.
  - 자기소개를 수정할 수 있다.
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
([ERD](https://www.erdcloud.com/d/yqbfZECmy5qipmPgj) 참고)
1. UserLink : 사용자가 등록한 링크들이 저장되는 데이터베이스
    - id : 사용자가 등록한 링크에 대한 고유 식별자(Long)
    - userId : 해당 링크를 등록한 사용자(User)
    - linkName : 링크 이름(String)
    - linkUrl : 링크 주소(String)
    - linkFaviconPath : 링크 파비콘 경로(String)
2. UserPushKeyword : 사용자가 등록한 알람 키워드들이 저장되는 데이터베이스
    - id : 사용자가 등록한 알람 키워드에 대한 고유 식별자(Long)
    - userId : 해당 알람 키워드를 등록한 사용자(User)
    - keyword : 키워드의 내용(String)
3. InterestedProject : 사용자가 등록한 관심있는 리스트가 저장되는 데이터베이스
    - userId : 관심 리스트를 등록한 사용자(User)
    - teamId : 사용자가 등록한 관심있는 리스트(Team)

### 에러 처리 전략
- -

## API 엔드포인트 설계
1. 개인정보 조회 : `GET` /info/{userId}
2. 42 인증 : `GET` /info/{userId}/42
3. 비밀번호 수정 : `POST` /info/{userId}/password
4. 프로필 조회 : `GET` /profile/{userId}
5. 닉네임 수정 : `POST` /profile/{userId}/nickname
6. 닉네임 중복확인 : `GET` /profile/{userId}/nickname/check
7. 프로필 이미지 수정 : `GET` /profile/{userId}/image
8. 자기소개 수정 : `POST` /profile/{userId}/intro
9. 링크 수정 : `POST` /profile/{userId}/link
<!-- 10. 알람 설정 : `POST` /alarm/{userId}
11. 알람 키워드 조회 : `GET` /alarm-keyword/{userId}
12. 알람 키워드 등록 : `POST` /alarm-keyword/{userId}
13. 알람 키워드 삭제 : `DELETE` /alarm-keyword/{userId}
14. 관심 리스트 조회 : `GET` /list/{userId}
15. 관심 리스트 등록 : `POST` /list/{userId}
16. 관심 리스트 삭제 : `DELETE` /list{userId} -->

## 다른 모듈과 상호작용 포인트
- - 