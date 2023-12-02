> NOTE:
> 
> - 로컬 환경에서 Node.js (v18.17.1) 와 MySQL (v8.0.35)을 직접 설치하였습니다.
> - 게시글을 자동화해서 삽입하였습니다. (depth = 1000 설정시, 게시글 1,000개 생성)
>  > WARNING:
>  >
>  > depth = 1001 부터는 [(성공) 재귀 쿼리](#성공-재귀-쿼리) 방법에서 제약이 있습니다.
>  > ```sql
>  > SQL Error [3636] [HY000]: Recursive query aborted after 1001 iterations. Try increasing @@cte_max_recursion_depth to a larger value.
>  > ```
> - postSeq (게시글 일련번호) = 999,998의 경우, 최대 depth인 999의 breadcrumbs를 보유합니다.
> - morgan 패키지에서 제공하는 http reponse time 을 기준으로 측정하였습니다. 즉, API ↔ DB 간의 처리시간만 측정합니다.

## 기존 post 테이블 사용

### 테이블 변경여부

기존 post 테이블 입니다.

```txt
Field       |Type        |Null|Key|Default          |Extra                                        |
------------+------------+----+---+-----------------+---------------------------------------------+
post_seq    |int         |NO  |PRI|                 |auto_increment                               |
user_seq    |int         |NO  |MUL|                 |                                             |
post_title  |varchar(60) |NO  |   |                 |                                             |
post_content|varchar(600)|YES |   |                 |                                             |
created_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED                            |
updated_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED on update CURRENT_TIMESTAMP|
parent_seq  |int         |YES |   |                 |                                             |
```

### 주요 비즈니스 로직

breadcrumbs를 도출하기 위해 루프를 돌며 부모게시글 일련번호를 탐색합니다.
breadcrumbs는 최상단 게시글에서 최하단 게시글 순으로 제공하기 때문에 reverse 메소드로 순서를 바꿉니다.

```js
const getBreadcrumbs = async (postSeq) => {
  const result = [];

  while (true) {
    const [parentRow] = await repository.selectParentPostSeq(postSeq);

    if (!parentRow) break;

    postSeq = parentRow.postSeq;
    result.push(postSeq);
  }

  return result.reverse();
};
```

### API 처리시간 결과

```bash
2023-11-22 11:38:01 ｜ info: GET /post/999998 ｜ 200 ｜ 408.321 ms
2023-11-22 11:38:03 ｜ info: GET /post/999998 ｜ 200 ｜ 424.991 ms
2023-11-22 11:38:04 ｜ info: GET /post/999998 ｜ 200 ｜ 374.986 ms
2023-11-22 11:38:05 ｜ info: GET /post/999998 ｜ 200 ｜ 368.107 ms
2023-11-22 11:38:06 ｜ info: GET /post/999998 ｜ 200 ｜ 319.344 ms
2023-11-22 11:38:07 ｜ info: GET /post/999998 ｜ 200 ｜ 342.028 ms
2023-11-22 11:38:08 ｜ info: GET /post/999998 ｜ 200 ｜ 298.099 ms
2023-11-22 11:38:10 ｜ info: GET /post/999998 ｜ 200 ｜ 369.197 ms
```

## (실패) depth 칼럼 추가

### 테이블 변경여부

기존 post 테이블에 depth 칼럼을 추가하였습니다.

```txt
Field       |Type        |Null|Key|Default          |Extra                                        |
------------+------------+----+---+-----------------+---------------------------------------------+
post_seq    |int         |NO  |PRI|                 |auto_increment                               |
user_seq    |int         |NO  |MUL|                 |                                             |
post_title  |varchar(60) |NO  |   |                 |                                             |
post_content|varchar(600)|YES |   |                 |                                             |
created_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED                            |
updated_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED on update CURRENT_TIMESTAMP|
parent_seq  |int         |YES |   |                 |                                             |
depth       |int         |NO  |   |                 |                                             |
```

### 주요 비즈니스 로직

breadcrumbs를 도출하기 위해 루프를 돌며 부모게시글 일련번호를 탐색합니다.
탐색과 동시에 depth를 breadcrumbs의 인덱스로 사용합니다. 즉, 탐색 이후 순서를 바꿀 필요가 없습니다.

```js
const getBreadcrumbs = async (postSeq) => {
  const result = [];

  while (true) {
    const [parentRow] = await repository.selectParentPostSeq(postSeq);

    if (!parentRow) break;

    postSeq = parentRow.postSeq;
    result[parentRow.depth] = postSeq;
  }

  return result;
};
```

### API 처리시간 결과

- [기존 post 테이블 사용](#기존-post-테이블-사용) 방법과 큰 차이가 없습니다. 즉, reverse 메소드의 비용은 적습니다.

  ```bash
  2023-11-22 11:17:54 ｜ info: GET /post/999998 ｜ 200 ｜ 711.773 ms
  2023-11-22 11:19:05 ｜ info: GET /post/999998 ｜ 200 ｜ 451.182 ms
  2023-11-22 11:19:07 ｜ info: GET /post/999998 ｜ 200 ｜ 511.406 ms
  2023-11-22 11:19:08 ｜ info: GET /post/999998 ｜ 200 ｜ 439.759 ms
  2023-11-22 11:19:09 ｜ info: GET /post/999998 ｜ 200 ｜ 337.697 ms
  2023-11-22 11:19:10 ｜ info: GET /post/999998 ｜ 200 ｜ 315.893 ms
  2023-11-22 11:19:12 ｜ info: GET /post/999998 ｜ 200 ｜ 344.556 ms
  2023-11-22 11:19:13 ｜ info: GET /post/999998 ｜ 200 ｜ 299.156 ms
  ```

- depth 칼럼에 대한 레코드 저장 비용만 늘어났습니다.

## (절반만 성공) path 칼럼 추가

### 테이블 변경여부

기존 post 테이블에 path 칼럼을 추가하였습니다.

```txt
Field       |Type        |Null|Key|Default          |Extra                                        |
------------+------------+----+---+-----------------+---------------------------------------------+
post_seq    |int         |NO  |PRI|                 |auto_increment                               |
user_seq    |int         |NO  |MUL|                 |                                             |
post_title  |varchar(60) |NO  |   |                 |                                             |
post_content|varchar(600)|YES |   |                 |                                             |
created_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED                            |
updated_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED on update CURRENT_TIMESTAMP|
parent_seq  |int         |YES |   |                 |                                             |
path        |json        |YES |   |                 |                                             |
```

### 주요 비즈니스 로직

게시글 조회시 path 칼럼만 추가됩니다. 추가로 처리할 비즈니스 로직은 존재하지 않습니다.

```sql
SELECT 
  ...
  p.path AS path
FROM 
  user AS u 
  INNER JOIN post AS p ON u.user_seq = p.user_seq 
WHERE 
  p.post_seq = ${postSeq};
```

### API 처리시간 결과

- [기존 post 테이블 사용](#기존-post-테이블-사용) 방법과, [depth 칼럼 추가](#실패-depth-칼럼-추가) 방법과 비교하면 처리시간이 크게 향상되었습니다. 

  ```bash
  2023-11-22 11:29:48 ｜ info: GET /post/999998 ｜ 200 ｜ 12.550 ms
  2023-11-22 11:29:49 ｜ info: GET /post/999998 ｜ 200 ｜ 5.212 ms
  2023-11-22 11:29:50 ｜ info: GET /post/999998 ｜ 200 ｜ 4.542 ms
  2023-11-22 11:29:51 ｜ info: GET /post/999998 ｜ 200 ｜ 3.453 ms
  2023-11-22 11:29:52 ｜ info: GET /post/999998 ｜ 200 ｜ 3.525 ms
  2023-11-22 11:29:52 ｜ info: GET /post/999998 ｜ 200 ｜ 5.208 ms
  ```

- 게시글 간의 관계에 수정이 있다면 큰 비용이 요구됩니다.

  ```
  1 ← 11 ← 21 ← 31 ← 41 ← 51
  1 ← 12 ← 22 ← 32 관계에서
  21의 부모게시글 일련번호를 12로 수정한다면,

  21 게시글의 path 를 [1, 11] 에서 [1, 12]
  31 게시글의 path 를 [1, 11, 21] 에서 [1, 12, 21]
  41 게시글의 path 를 [1, 11, 21, 31] 에서 [1, 12, 21, 31]
  51 게시글의 path 를 [1, 11, 21, 31, 41] 에서 [1, 12, 21, 31, 41]
  총 4번의 수정 작업이 요구됩니다.
  ```

- path 칼럼에 대한 레코드 저장 비용이 큽니다. 조상 게시글 일련번호를 모두 문자열로 저장하기 때문입니다.

## (성공) 재귀 쿼리

### 테이블 변경여부

기존 post 테이블 입니다.

### 주요 비즈니스 로직

breadcrumbs를 도출하기 위해 루프를 돌며 부모게시글 일련번호 탐색을 API단에서 하지 않고, DB단에서 처리합니다.

```sql
WITH RECURSIVE cte AS (
  SELECT 
    post_seq, 
    parent_seq 
  FROM 
    post 
  WHERE 
    post_seq = ${postSeq} 
  UNION ALL 
  SELECT 
    p.post_seq, 
    p.parent_seq 
  FROM 
    post AS p 
    INNER JOIN cte AS c ON c.parent_seq = p.post_seq
) 
SELECT 
  post_seq AS postSeq 
FROM 
  cte;
```

### API 처리시간 결과

- [path 칼럼 추가](#절반만-성공-path-칼럼-추가) 방법과 비슷한 처리시간 향상을 보여줍니다. 

  ```bash
  2023-11-22 11:36:25 ｜ info: GET /post/999998 ｜ 200 ｜ 26.605 ms
  2023-11-22 11:36:26 ｜ info: GET /post/999998 ｜ 200 ｜ 11.166 ms
  2023-11-22 11:36:27 ｜ info: GET /post/999998 ｜ 200 ｜ 9.776 ms
  2023-11-22 11:36:28 ｜ info: GET /post/999998 ｜ 200 ｜ 9.662 ms
  2023-11-22 11:36:29 ｜ info: GET /post/999998 ｜ 200 ｜ 6.683 ms
  2023-11-22 11:36:30 ｜ info: GET /post/999998 ｜ 200 ｜ 6.329 ms
  2023-11-22 11:36:30 ｜ info: GET /post/999998 ｜ 200 ｜ 5.370 ms
  2023-11-22 11:36:31 ｜ info: GET /post/999998 ｜ 200 ｜ 5.745 ms
  ```

- 다음과 같이 수정에 대한 비용도 감소합니다.

  ```
  1 ← 11 ← 21 ← 31 ← 41 ← 51
  1 ← 12 ← 22 ← 32 관계에서
  21의 부모게시글 일련번호를 12로 수정한다면, 그대로 하나의 수정 작업만 요구됩니다.
  ```

## (절반만 성공) 클로저 테이블

### 테이블 변경여부

- 기존 post 테이블에 parent_seq 칼럼을 제거하였습니다.

  ```text
  Field       |Type        |Null|Key|Default          |Extra                                        |
  ------------+------------+----+---+-----------------+---------------------------------------------+
  post_seq    |int         |NO  |PRI|                 |auto_increment                               |
  user_seq    |int         |NO  |MUL|                 |                                             |
  post_title  |varchar(60) |NO  |   |                 |                                             |
  post_content|varchar(600)|YES |   |                 |                                             |
  created_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED                            |
  updated_at  |timestamp   |NO  |   |CURRENT_TIMESTAMP|DEFAULT_GENERATED on update CURRENT_TIMESTAMP|
  ```

- 또한, post_has_closure 테이블을 추가하였습니다.

  ```text
  Field     |Type|Null|Key|Default|Extra|
  ----------+----+----+---+-------+-----+
  parent_seq|int |NO  |PRI|       |     |
  sub_seq   |int |NO  |PRI|       |     |
  ```

### 주요 비즈니스 로직

breadcrumbs를 도출하기 위해 게시글 일련번호와 매핑된 조상 게시글 일련번호를 모두 가져옵니다.

```sql
SELECT
  parent_seq AS postSeq
FROM post AS p
LEFT JOIN post_has_closure AS pc 
  ON p.post_seq = pc.parent_seq
WHERE 
  pc.sub_seq = ${postSeq};
```

### API 처리시간 결과

- [재귀 쿼리](#성공-재귀-쿼리) 방법과 비슷한 처리시간 향상을 보여줍니다.

  ```bash
  2023-12-03 00:59:21 ｜ info: GET /post/999998 ｜ 200 ｜ 22.453 ms
  2023-12-03 00:59:23 ｜ info: GET /post/999998 ｜ 200 ｜ 10.461 ms
  2023-12-03 00:59:24 ｜ info: GET /post/999998 ｜ 200 ｜ 11.470 ms
  2023-12-03 00:59:24 ｜ info: GET /post/999998 ｜ 200 ｜ 9.930 ms
  2023-12-03 00:59:25 ｜ info: GET /post/999998 ｜ 200 ｜ 9.177 ms
  2023-12-03 00:59:26 ｜ info: GET /post/999998 ｜ 200 ｜ 6.176 ms
  2023-12-03 00:59:27 ｜ info: GET /post/999998 ｜ 200 ｜ 5.942 ms
  ```
- post_has_closure 테이블의 레코드 저장 비용이 큽니다. post 테이블의 게시글의 depth 개수만큼 post_has_closure 테이블에 레코드를 가지고 있기 때문입니다.

## 참고문헌

> https://dev.mysql.com/doc/refman/8.0/en/with.html#common-table-expressions-recursion-limits
> 
> https://www.yes24.com/Product/Goods/5269099