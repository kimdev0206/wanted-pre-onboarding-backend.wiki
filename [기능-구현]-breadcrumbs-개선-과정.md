> NOTE:
> 
> - 로컬 환경에서 테스트하였습니다.
> - 446개의 데이터를 자동화해서 삽입하였습니다. 
> - postSeq(게시글 일련번호) = 985의 경우, 최대 depth인 99의 breadcrumbs를 보유합니다.
> - morgan 라이브러리에서 제공하는 http reponse time 을 기준으로 측정하였습니다.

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

### API 수동 테스트 결과

```bash
2023-11-19 16:44:28 ｜ info: GET /post/985 ｜ 200 ｜ 65.068 ms
2023-11-19 16:44:30 ｜ info: GET /post/985 ｜ 200 ｜ 43.572 ms
2023-11-19 16:44:31 ｜ info: GET /post/985 ｜ 200 ｜ 54.879 ms
2023-11-19 16:44:32 ｜ info: GET /post/985 ｜ 200 ｜ 44.456 ms
2023-11-19 16:44:33 ｜ info: GET /post/985 ｜ 200 ｜ 43.368 ms
2023-11-19 16:44:53 ｜ info: GET /post/985 ｜ 200 ｜ 45.677 ms
2023-11-19 16:44:54 ｜ info: GET /post/985 ｜ 200 ｜ 54.271 ms
2023-11-19 16:44:55 ｜ info: GET /post/985 ｜ 200 ｜ 42.413 ms
2023-11-19 16:44:56 ｜ info: GET /post/985 ｜ 200 ｜ 51.320 ms
2023-11-19 16:45:05 ｜ info: GET /post/985 ｜ 200 ｜ 45.636 m
```

## 2. depth 칼럼 추가

### post 테이블

post 테이블에 depth 칼럼을 추가하였습니다.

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

### 테스트 결과

```bash
2023-11-19 16:28:13 ｜ info: GET /post/985 ｜ 200 ｜ 67.805 ms
2023-11-19 16:28:14 ｜ info: GET /post/985 ｜ 200 ｜ 54.036 ms
2023-11-19 16:28:15 ｜ info: GET /post/985 ｜ 200 ｜ 47.615 ms
2023-11-19 16:28:16 ｜ info: GET /post/985 ｜ 200 ｜ 66.524 ms
2023-11-19 16:28:17 ｜ info: GET /post/985 ｜ 200 ｜ 43.292 ms
2023-11-19 16:28:17 ｜ info: GET /post/985 ｜ 200 ｜ 55.334 ms
2023-11-19 16:28:18 ｜ info: GET /post/985 ｜ 200 ｜ 66.914 ms
2023-11-19 16:28:19 ｜ info: GET /post/985 ｜ 200 ｜ 42.921 ms
2023-11-19 16:28:20 ｜ info: GET /post/985 ｜ 200 ｜ 40.607 ms
2023-11-19 16:28:22 ｜ info: GET /post/985 ｜ 200 ｜ 44.841 ms
```

## 3. depth 칼럼 제거, path 칼럼 추가