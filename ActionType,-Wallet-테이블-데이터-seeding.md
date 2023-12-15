# 구조 설명
현재 어드민 페이지에서 사용자 행동과 월렛 항목을 DB로 관리하도록 기획이 됨에 따라 기존에 Enum으로만 사용되던 형태를 Enum과 DB가 혼재된 형태로 리팩토링하게 되었습니다.
ActionTypeEnum이란 클래스로 Enum 형태로 관리가 되고 ActionType 테이블에서 DB 형태로 관리가 됩니다.
여기서 추적 기능을 위해 추적 로직에 이용이 되는 데이터들을 Enum + DB 형태로 사용을 하고 그 외에 추적은 필요 없지만 단순 카테고리성 데이터로 필요한 녀석들은 DB에만 존재하는 형태가 되겠습니다.
그에따라 ActionType과 Wallet에 seed data를 넣어놓아야하고, 나중에 업적/칭호 파트가 구현되면 해당 테이블에도 seed data가 필요합니다.

# DB 구조
## ActionType
- code
- action_type_name
- is_deleteable
## Wallet
- action_type_coe
- value

# seed data
