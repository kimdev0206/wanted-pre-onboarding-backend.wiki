> NOTE:
> 
> - 로컬 환경에서 Node.js (v18.17.1) 와 MySQL (v8.0.35)을 직접 설치하였습니다.
> - 게시글을 자동화해서 삽입하였습니다. (depth = 1000 설정시, 게시글 4,995개 생성 / 게시글 4,991개 적재 / 4개 손실)
> - postSeq (게시글 일련번호) = 9,995의 경우, 최대 depth인 999의 breadcrumbs를 보유합니다.
> - morgan 패키지에서 제공하는 http reponse time 을 기준으로 측정하였습니다. 즉, API ↔ DB 간의 처리시간만 측정합니다.

## 1. 기존 post 테이블 사용

### post 테이블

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
2023-11-22 09:19:56 ｜ info: GET /post/9995 ｜ 200 ｜ 428.788 ms
2023-11-22 09:19:58 ｜ info: GET /post/9995 ｜ 200 ｜ 383.307 ms
2023-11-22 09:20:00 ｜ info: GET /post/9995 ｜ 200 ｜ 415.658 ms
2023-11-22 09:20:01 ｜ info: GET /post/9995 ｜ 200 ｜ 343.766 ms
2023-11-22 09:20:02 ｜ info: GET /post/9995 ｜ 200 ｜ 323.708 ms
2023-11-22 09:20:03 ｜ info: GET /post/9995 ｜ 200 ｜ 288.164 ms
2023-11-22 09:20:04 ｜ info: GET /post/9995 ｜ 200 ｜ 347.129 ms
2023-11-22 09:20:05 ｜ info: GET /post/9995 ｜ 200 ｜ 333.734 ms
```

## 2. depth 칼럼 추가

### post 테이블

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

[1. 기존 post 테이블 사용](#1-기존-post-테이블-사용) 방법과 큰 차이가 없습니다. 즉, reverse 메소드의 비용은 적습니다. 본 방법은 칼럼 저장 비용만 늘어났습니다.

```bash
<depth를 늘리는 과정에 이슈를 발견하여 파악중입니다.>
```

## 3. path 칼럼 추가

### post 테이블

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
  p.post_title AS postTitle, 
  p.post_content AS postContent, 
  u.user_email AS userEmail, 
  u.user_seq AS userSeq, 
  p.created_at AS createdAt, 
  p.updated_at As updatedAt, 
  p.path AS path              // +++ 추가 
FROM 
  user AS u 
  INNER JOIN post AS p ON u.user_seq = p.user_seq 
WHERE 
  p.post_seq = ${postSeq};
```

### API 처리시간 결과

[1. 기존 post 테이블 사용](#1-기존-post-테이블-사용) 방법과, [2. depth 칼럼 추가](#2-depth-칼럼-추가) 방법과 비교하면 처리시간이 크게 향상되었습니다. 단, 게시글 간의 관계에 수정이 있다면 큰 비용이 요구됩니다.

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

```bash
<depth를 늘리는 과정에 이슈를 발견하여 파악중입니다.>
```

## 4. 재귀 쿼리

### post 테이블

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

[3. path 칼럼 추가](#3-path-칼럼-추가) 방법과 비슷한 처리시간 향상을 보여줍니다. 또한 다음과 같이 수정에 대한 비용도 감소합니다.

```
1 ← 11 ← 21 ← 31 ← 41 ← 51
1 ← 12 ← 22 ← 32 관계에서
21의 부모게시글 일련번호를 12로 수정한다면, 그대로 하나의 수정 작업만 요구됩니다.
```

```bash
2023-11-22 09:13:18 ｜ info: GET /post/9995 ｜ 200 ｜ 21.947 ms
2023-11-22 09:13:32 ｜ info: GET /post/9995 ｜ 200 ｜ 10.203 ms
2023-11-22 09:13:33 ｜ info: GET /post/9995 ｜ 200 ｜ 9.644 ms
2023-11-22 09:13:34 ｜ info: GET /post/9995 ｜ 200 ｜ 6.888 ms
2023-11-22 09:13:35 ｜ info: GET /post/9995 ｜ 200 ｜ 8.414 ms
2023-11-22 09:13:37 ｜ info: GET /post/9995 ｜ 200 ｜ 6.082 ms
2023-11-22 09:13:37 ｜ info: GET /post/9995 ｜ 200 ｜ 5.775 ms
2023-11-22 09:13:38 ｜ info: GET /post/9995 ｜ 200 ｜ 7.011 ms
```