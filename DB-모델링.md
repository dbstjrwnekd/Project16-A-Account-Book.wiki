### 이전 버전
**주요 변경 사항**
- 공용가계부 기능을 고려하여, 해당 가계부에 속해있는 유저들을 임베디드 타입으로 accounts collection에 저장한다.
- 거래내역(transaction)은 soft delete를 하기 위해 isDeleted 필드를 추가한다.
- 가계부 초대시 친구 목록을 보여주기 위해, 닉네임과 프로필 링크를 user collection에 추가한다.
![스크린샷 2020-12-10 오전 1 11 50](https://user-images.githubusercontent.com/43772082/101655204-b0215280-3a84-11eb-9a8c-75a0a332064f.png)
