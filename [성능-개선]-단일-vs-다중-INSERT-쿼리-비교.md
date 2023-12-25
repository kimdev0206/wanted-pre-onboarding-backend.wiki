## 배경

breadcrumbs sibling 테스트 데이터 삽입 프로그램의 siblingSize = 100 을 설정하였습니다. Post 테이블에는 900 개의 레코드가 PostHasClosure 테이블에는 4,500 개의 레코드가 삽입됩니다.

Post 테이블 대상이되는 삽입 쿼리들은 공통적으로 단일 INSERT 쿼리로 처리하였습니다. 해당 쿼리도 다중 쿼리로 처리할 수 있지만, 아직 [[성능 개선] breadcrumbs 쓰기 작업 비교 과정 - (절반만 성공) 클로저 테이블](https://github.com/yongki150/wanted-pre-onboarding-backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-breadcrumbs-%EC%93%B0%EA%B8%B0-%EC%9E%91%EC%97%85-%EB%B9%84%EA%B5%90-%EA%B3%BC%EC%A0%95) 이 파악되지 않아 다중 쿼리 유실 시, 손실이 더 크기 때문입니다.

다음은 PostHasClosure 테이블 레코드 대상이되는 삽입 쿼리들을 비교하였습니다.

## 단일 INSERT 쿼리 실행 시간

```bash
[Done] exited with code=0 in 14.122 seconds
```

## lv별 다중 INSERT 쿼리 실행 시간

```bash
[Done] exited with code=0 in 6.528 seconds
```