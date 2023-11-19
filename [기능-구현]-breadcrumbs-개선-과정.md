> NOTE:
> 
> - 로컬 환경에서 Node.js (v18.17.1) 와 MySQL (v8.0.35)을 직접 설치하였습니다.
> - 게시글을 자동화해서 삽입하였습니다. (depth = 100 설정시, 495개의 게시글 생성)
> - postSeq (게시글 일련번호) = 985의 경우, 최대 depth인 99의 breadcrumbs를 보유합니다.
> - morgan 패키지에서 제공하는 http reponse time 을 기준으로 측정하였습니다. 즉, API ↔ DB 간의 처리시간만 측정합니다.

## 1. 기존 post 테이블 사용

### post 테이블

기존 post 테이블을 그대로 사용하였습니다.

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
2023-11-19 19:06:45 ｜ info: GET /post/985 ｜ 200 ｜ 64.945 ms
2023-11-19 19:06:47 ｜ info: GET /post/985 ｜ 200 ｜ 75.185 ms
2023-11-19 19:06:48 ｜ info: GET /post/985 ｜ 200 ｜ 43.280 ms
2023-11-19 19:06:49 ｜ info: GET /post/985 ｜ 200 ｜ 43.659 ms
2023-11-19 19:06:50 ｜ info: GET /post/985 ｜ 200 ｜ 52.895 ms
2023-11-19 19:06:51 ｜ info: GET /post/985 ｜ 200 ｜ 55.614 ms
2023-11-19 19:06:52 ｜ info: GET /post/985 ｜ 200 ｜ 41.516 ms
2023-11-19 19:06:52 ｜ info: GET /post/985 ｜ 200 ｜ 59.687 ms
2023-11-19 19:06:53 ｜ info: GET /post/985 ｜ 200 ｜ 55.914 ms
2023-11-19 19:06:54 ｜ info: GET /post/985 ｜ 200 ｜ 43.288 ms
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

depth 칼럼을 추가하지 않은 경우와 큰 차이가 없습니다. 즉, 칼럼 저장 비용만 늘어났습니다.

```bash
2023-11-19 19:10:27 ｜ info: GET /post/985 ｜ 200 ｜ 68.400 ms
2023-11-19 19:12:53 ｜ info: GET /post/985 ｜ 200 ｜ 46.695 ms
2023-11-19 19:12:54 ｜ info: GET /post/985 ｜ 200 ｜ 46.806 ms
2023-11-19 19:12:55 ｜ info: GET /post/985 ｜ 200 ｜ 49.077 ms
2023-11-19 19:12:56 ｜ info: GET /post/985 ｜ 200 ｜ 56.988 ms
2023-11-19 19:12:57 ｜ info: GET /post/985 ｜ 200 ｜ 50.332 ms
2023-11-19 19:12:58 ｜ info: GET /post/985 ｜ 200 ｜ 47.869 ms
2023-11-19 19:12:59 ｜ info: GET /post/985 ｜ 200 ｜ 55.908 ms
2023-11-19 19:13:00 ｜ info: GET /post/985 ｜ 200 ｜ 42.179 ms
2023-11-19 19:13:00 ｜ info: GET /post/985 ｜ 200 ｜ 49.129 ms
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

```js
const query = `
  SELECT 	
    p.post_title AS postTitle,
    p.post_content AS postContent,
    u.user_email AS userEmail,
    u.user_seq AS userSeq,
    p.created_at AS createdAt,
    p.updated_at As updatedAt,
    p.path AS path                // +++ 추가
  FROM user AS u      
  INNER JOIN post AS p
    ON u.user_seq = p.user_seq
  WHERE p.post_seq = ${postSeq};
`;
```

### API 처리시간 결과

여타 방법과 비교하여 눈에 띄는 단축입니다. 단, 게시글에 수정이 필요하다면 관련 레코드를 모두 수정해주어야합니다.

```bash
2023-11-19 18:43:50 ｜ info: GET /post/985 ｜ 200 ｜ 12.606 ms
2023-11-19 18:43:58 ｜ info: GET /post/985 ｜ 200 ｜ 4.988 ms
2023-11-19 18:43:59 ｜ info: GET /post/985 ｜ 200 ｜ 3.041 ms
2023-11-19 18:44:00 ｜ info: GET /post/985 ｜ 200 ｜ 2.855 ms
2023-11-19 18:44:01 ｜ info: GET /post/985 ｜ 200 ｜ 3.988 ms
2023-11-19 18:44:02 ｜ info: GET /post/985 ｜ 200 ｜ 3.059 ms
2023-11-19 18:44:02 ｜ info: GET /post/985 ｜ 200 ｜ 2.480 ms
2023-11-19 18:44:03 ｜ info: GET /post/985 ｜ 200 ｜ 2.778 ms
2023-11-19 18:44:04 ｜ info: GET /post/985 ｜ 200 ｜ 2.618 ms
2023-11-19 18:44:05 ｜ info: GET /post/985 ｜ 200 ｜ 3.404 ms
```