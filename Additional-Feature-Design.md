## 0. 참고한 레퍼런스
[1. 데이터 모델링](https://inpa.tistory.com/entry/DB-%F0%9F%93%9A-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8%EB%A7%81-1N-%EA%B4%80%EA%B3%84-%F0%9F%93%88-ERD-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8)

## 1. 개수 상호작용에 대한 설계
### 1) 필요한 기능
- [ ] `ProductVO`, `PurchaseVO`에 개수 설정 추가
- [ ] (UI) 구입 시 개수 설정 가능, 리스트에서 개수 확인 가능
- [ ] `UPDATE` 시 개수 설정 추가, `SELECT` 시 개수 확인 추가
- [ ] 개수만큼 구입하면 총 개수에 반영할 수 있도록 하기
- [ ] (UI) 개수 구입 시 유효성 확인은 javascript alert로 바로 확인하기

### 2) DB 구조
![image](https://github.com/WinterHana/MVC-Practice-Project/assets/102120762/ce4da9ac-95e5-46ed-8bd6-d3b70e8cf94d)

1. Transaction에 `prod_count`, Product에 `count` column을 추가함
2. 장바구니 설계를 위해 테이블 간의 관계는 나중에 바꿀 예정

## 2. 돈을 이용한 구입 설계


## 3. 장바구니 설계


## 4. 상호작용 설계
