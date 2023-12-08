## 배경

[[성능 개선] breadcrumbs 읽기 작업 개선 과정](https://github.com/yongki150/wanted-pre-onboarding-backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-breadcrumbs-%EC%9D%BD%EA%B8%B0-%EC%9E%91%EC%97%85-%EA%B0%9C%EC%84%A0-%EA%B3%BC%EC%A0%95)에서 성공한 두 가지 방법을 비교한 뒤, 최종 breadcrumbs 구현 방법을 선정합니다.

## 잠정적 결론

재귀 쿼리 방법으로 선정하였습니다. 클로저 테이블 방법의 계층 간 매핑 데이터를 삽입하는 과정이 불안정하기 때문입니다.

<br/>

> NOTE:
> 
> - 로컬 환경에서 Node.js (v18.17.1) 와 MySQL (v8.0.35)을 직접 설치하였습니다.
> - 게시글을 자동화해서 삽입하였습니다. maxLv = 10, siblingSize = 1,000 설정시,
>   - 재귀 쿼리 방법: 게시글 9,001개 삽입합니다.
>   - 클로저 테이블 방법: (게시글 + 계층 간 매핑 데이터) 54,001개 삽입합니다.
> 
>     > WARNING:
>     > 
>     > 클로저 테이블 방법의 Promise.allSettled()을 통한 삽입 과정에서, **간혹 프로미스가 유실(cf. 545/54,001개 유실)되는 것을 감지하였습니다. 어떤 것이 유실된 것인지 모니터링이 필요합니다.**
> - jest 프레임워크에서 제공하는 실행시간을 기준으로 측정하였습니다. 
> - 쓰기 작업 시나리오는 다음과 같습니다.
>
>   <table>
>   <tr>
>   <th>수정 작업 시나리오</th>
>   <th>삭제 작업 시나리오</th>
>   </tr>
>   <tr>
>   <td><img src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/d62aab11-8527-474a-9f7c-7e3995844f39"/></td>
>   <td><img src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/e5f3289e-bf70-4375-986a-25f43b4324dd"/></td>
>   </tr>
>   </table>

## 재귀 쿼리

### 테이블 정보

post 테이블입니다.

```txt
Field       |Type        |Null|Key|Default          |Extra                                        |
------------+------------+----+---+-----------------+---------------------------------------------+
post_seq    |int         |NO  |PRI|                 |auto_increment                               |
user_seq    |int         |NO  |MUL|                 |                                             |
post_title  |varchar(60) |NO  |   |                 |                                             |
post_content|varchar(600)|YES |   |                 |                                             |
created_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED                            |
updated_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED on update CURRENT_TIMESTAMP|
super_seq   |int         |YES |   |                 |                                             |
```

### 수정 작업 주요 비즈니스 로직

```sql
UPDATE
  post
SET
  super_seq = ${superSeq}
WHERE 
  user_seq = ${userSeq}
  AND post_seq = ${postSeq};
```

### 삭제 작업 주요 비즈니스 로직

자식 게시글을 찾는 비용이 큽니다. 자식이 여러개일 경우, 각 자식의 breadcrumbs를 조회해서 삭제하고자 하는 현재 게시글과 일치하는지를 확인해야하기 때문입니다.

```js
async function deleteBreadcrumbs({ postSeq, userSeq }) {
  const [..., superTree, child] = await Promise.all([
    ...
    getSuperTree(postSeq),
    getChild(postSeq),
  ]);

  const promises = child.map((subSeq) => getSuperTree(subSeq));

  const subSeq = [await Promise.allSettled(promises)].filter(
    (superTree) => (postSeq = superTree.at(-1))
  );
  const superSeq = superTree.at(-1);

  await Promise.allSettled([
    repository.updateSuperTree({ postSeq: subSeq, userSeq, superSeq }),
    repository.deletePost({ postSeq, userSeq }),
  ]);

  return Promise.resolve(statusCodes.NO_CONTENT);
}
```

### 단위 테스트 실행시간 결과

- 단일 자식

  ```bash
  PASS  usecases/post-breadcrumbs-usecase.test.js (6.7 s)
    부모 게시글 일련번호 수정
      √ 부모 게시글 일련번호 수정 (162 ms)
      √ 부모 게시글 일련번호 수정 (변경된 요소 존재하지 않음) (29 ms)
    게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결
      √ 게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결 (27 ms)

  Test Suites: 1 passed, 1 total
  Tests:       3 passed, 3 total
  Snapshots:   0 total
  Time:        6.822 s, estimated 8 s
  ```

- 다중 자식

  ```bash
  PASS  usecases/post-breadcrumbs-usecase.test.js (9.545 s)
    부모 게시글 일련번호 수정
      √ 부모 게시글 일련번호 수정 (216 ms)
      √ 부모 게시글 일련번호 수정 (변경된 요소 존재하지 않음) (30 ms)
    게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결
      √ 게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결 (1538 ms)

  Test Suites: 1 passed, 1 total
  Tests:       3 passed, 3 total
  Snapshots:   0 total
  Time:        10.291 s
  ```

## 클로저 테이블

### 테이블 정보

- post 테이블입니다.

  ```txt
  Field       |Type        |Null|Key|Default          |Extra                                        |
  ------------+------------+----+---+-----------------+---------------------------------------------+
  post_seq    |int         |NO  |PRI|                 |auto_increment                               |
  user_seq    |int         |NO  |MUL|                 |                                             |
  post_title  |varchar(60) |NO  |   |                 |                                             |
  post_content|varchar(600)|YES |   |                 |                                             |
  created_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED                            |
  updated_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED on update CURRENT_TIMESTAMP|
  ```

- 계층 관계를 정의한 post_has_closure 테이블입니다. post 테이블과 관계를 맺지 않았습니다.

  ```txt
  Field     |Type|Null|Key|Default|Extra|
  ----------+----+----+---+-------+-----+
  super_seq |int |NO  |PRI|       |     |
  sub_seq   |int |NO  |PRI|       |     |
  ```

### 수정 작업 주요 비즈니스 로직

```sql
UPDATE
  post_has_closure
SET
  super_seq = ${superSeq}
WHERE
  super_seq = (
    SELECT
      TB.super_seq
    FROM (
      SELECT
        super_seq
      FROM post_has_closure
      WHERE
        sub_seq = ${postSeq}
      ORDER BY
        super_seq DESC
      LIMIT
        1
    ) AS TB
  );
```

### 삭제 작업 주요 비즈니스 로직

```sql
DELETE
FROM
  post_has_closure
WHERE
  super_seq = ${postSeq}
  OR sub_seq = ${postSeq};
```

### 단위 테스트 처리시간 결과

- 단일 자식

  ```bash
  PASS  usecases/post-breadcrumbs-usecase.test.js (7.293 s)
    부모 게시글 일련번호 수정
      √ 부모 게시글 일련번호 수정 (204 ms)
      √ 부모 게시글 일련번호 수정 (변경된 요소 존재하지 않음) (42 ms)
    게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결
      √ 게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결 (85 ms)

  Test Suites: 1 passed, 1 total
  Tests:       3 passed, 3 total
  Snapshots:   0 total
  Time:        7.415 s
  ```

- 다중 자식

  [재귀 쿼리 방법의 실행시간 결과](#단위-테스트-실행시간-결과)와 비교하였을 때, 삭제 작업에 대해서 성능 향상을 기대해보았지만 큰 차이가 보이지 않습니다.

  ```bash
  PASS  usecases/post-breadcrumbs-usecase.test.js (9.554 s)
  부모 게시글 일련번호 수정
    √ 부모 게시글 일련번호 수정 (289 ms)
    √ 부모 게시글 일련번호 수정 (변경된 요소 존재하지 않음) (25 ms)
  게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결
    √ 게시글 삭제 후, 부모 게시글과 손자 게시글 계층 연결 (1582 ms)

  Test Suites: 1 passed, 1 total
  Tests:       3 passed, 3 total
  Snapshots:   0 total
  Time:        9.681 s, estimated 10 s
  ```
