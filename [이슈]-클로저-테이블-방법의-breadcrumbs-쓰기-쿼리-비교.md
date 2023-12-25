## 배경

siblingSize = 1,000 설정 시, 테스트 데이터 삽입 과정에서 프로미스 작업중 간혹 일부가 유실(cf. 4/54,000개 유실)되는 것을 감지하였습니다. PostHasClosure 테이블 레코드 대상이되는 삽입 쿼리들을 다중 쿼리로 처리해보았습니다.

## 단일 INSERT 쿼리

```bash
[Running] node "c:\dev\wanted-pre-onboarding-backend\apps\insert-breadcrumbs-sibling.js"
[Done] exited with code=0 in 84.88 seconds
```
Post 테이블은 8,997/9,000 개의 레코드가 삽입되었습니다. 3개 유실되었습니다.

PostHasClosure 테이블은 45,000 개의 레코드가 모두 삽입되었습니다.

## 한 개의 다중 INSERT 쿼리

```bash
[Running] node "c:\dev\wanted-pre-onboarding-backend\apps\insert-breadcrumbs-sibling.js"
[Done] exited with code=1 in 27.797 seconds
```

Post 테이블은 8,997/9,000 개의 레코드가 삽입되었습니다. 3개 유실되었습니다.

PostHasClosure 테이블은 45,000 개의 레코드가 모두 삽입되었습니다.

단, 다음과 같이 중복 레코드 에러가 발생하였습니다.

```
2023-12-25 20:10:44 ｜ [31merror[39m: Error: Duplicate entry '1-10' for key 'post_has_closure.PRIMARY'
    at PromisePool.query (c:\dev\wanted-pre-onboarding-backend\node_modules\mysql2\promise.js:356:22)
    at Object.insertBreadcrumbs (c:\dev\wanted-pre-onboarding-backend\repositories\post-repository.js:67:16)
    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)
```

의문점은 프로미스 실행 전 다중 쿼리를 확인해보면, 1-10 관련 레코드는 한 개만 존재한다는 점입니다.

## lv별 다중 INSERT 쿼리

```bash
[Running] node "c:\dev\wanted-pre-onboarding-backend\apps\insert-breadcrumbs-sibling.js"
[Done] exited with code=0 in 21.554 seconds
```

Post 테이블은 8,996/9,000 개의 레코드가 삽입되었습니다. 4개 유실되었습니다.

PostHasClosure 테이블은 45,000 개의 레코드가 모두 삽입되었습니다.

중복 레코드 에러는 발생하지 않았습니다.