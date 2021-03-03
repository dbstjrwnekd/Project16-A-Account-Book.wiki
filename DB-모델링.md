### 현재 버전
**변경 이유**
- 관계를 맺고 있는 데이터 구조가 복잡하고 이로 인해 쿼리문이 복잡해진다.
- 자주 변경될 수 있다.
- 기존 구조는 account에 리스트 형식으로 N개의 id를 가지고 있도록 구현하여 쿼리가 복잡해지고 성능이 떨어지는 이슈가 발생했다.

**설계 이슈**
- account와 method, category의 관계를 1:N으로 해석할지, 다대다로 해석할지?
  - account별로 커스텀한 method와 category가 있는 구조이므로 account에 종속적이고 1:N으로 봐야 한다.
  - 서로 커스텀하게 만들어도 "식품"같은 여러 사람이 자주 사용하는 카테고리가 있으면 역할도 같고 이름도 같은 레코드가
    가계부별로 독립적으로 생겨 자원이 낭비된다. 다대다 관계로 만들고 연관 테이블을 만드는 것이 좋다.

**이슈 결론**
- 가계부별로 이름이 같은 method나 category가 존재한다고 하더라도, 이들은 독립적인 개념이다.
- 특정 가계부에서 데이터를 수정하면 다른 가계부의 데이터에 영향을 끼칠 수 있다.
- 따라서 account와 method/category는 서로 1:N관계이다.

**주요 변경 사항**
- user와 account는 다대다 관계이므로 연관 테이블로 구현
- transaction과 account는 1:N 관계이므로 외래키 필드 추가

![image](https://user-images.githubusercontent.com/34386511/109819534-80df4380-7c77-11eb-8b1d-792c65639d30.png)


### 이전 버전
**주요 변경 사항**
- 공용가계부 기능을 고려하여, 해당 가계부에 속해있는 유저들을 임베디드 타입으로 accounts collection에 저장한다.
- 거래내역(transaction)은 soft delete를 하기 위해 isDeleted 필드를 추가한다.
- 가계부 초대시 친구 목록을 보여주기 위해, 닉네임과 프로필 링크를 user collection에 추가한다.
![스크린샷 2020-12-10 오전 1 11 50](https://user-images.githubusercontent.com/43772082/101655204-b0215280-3a84-11eb-9a8c-75a0a332064f.png)
