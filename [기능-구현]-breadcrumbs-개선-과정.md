> NOTE:
> 
> - 로컬 환경에서 테스트하였습니다.
> - 446개의 데이터를 자동화해서 삽입하였습니다. 
> - postSeq(게시글 일련번호) = 985의 경우, 최대 depth인 99의 breadcrumbs를 보유합니다.

## 1. 기존 post 테이블 사용

비즈니스 로직을 처리할 때, breadcrumbs를 도출하기 위해 루프를 돌며 부모게시글 일련번호를 탐색합니다. 

### post 테이블

![image](https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/f82634d1-bcc2-49ef-abd4-8fab421b29db)

### API 수동 테스트 결과

![image](https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/530e3b81-350e-4f1f-b222-e92b0399bce9)

## 2. depth 칼럼 추가

## 3. depth 칼럼 제거, path 칼럼 추가