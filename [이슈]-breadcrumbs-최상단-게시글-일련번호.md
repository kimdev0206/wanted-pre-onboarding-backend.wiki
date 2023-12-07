## 배경

breadcrumbs 최상단 게시글 일련번호 는 0으로 정하였습니다. 
최상단 게시글 일련번호는 다음과 같은 쿼리로 DB에 접근합니다.

```sql
INSERT INTO post
(post_seq, parent_seq, user_seq, post_title, post_content)
VALUES
(0, null, 28, 'Dynamic Program Consultant', '');

INSERT INTO post
(post_seq, parent_seq, user_seq, post_title, post_content)
VALUES
(1, 0, 28, 'Human Optimization Architect', '');
```

하지만 레코드를 확인해보면, post_seq = 0 는 의도한 바와 달리 auto increment에 의해 post_seq = 2의 레코드로 저장됩니다.

```txt
post_seq|user_seq|post_title                       |post_content|created_at         |updated_at         |parent_seq|
--------+--------+---------------------------------+------------+-------------------+-------------------+----------+
       2|      28|Dynamic Program Consultant       |            |2023-11-21 20:29:22|2023-11-21 20:29:22|          |
       1|      28|Human Optimization Architect     |            |2023-11-21 20:29:22|2023-11-21 20:29:22|         0|
```

## (실패) INT 타입 최댓값

최상단 게시글 일련번호만 예외로 MySQL의 INT 타입 최댓값을 설정합니다. (`postSeq = 2_147_483_647`)

```sql
INSERT INTO post
(post_seq, parent_seq, user_seq, post_title, post_content)
VALUES
(2147483647, null, 28, 'Legacy Accounts Planner', '');

INSERT INTO post
(post_seq, parent_seq, user_seq, post_title, post_content)
VALUES
(1, 2147483647, 28, 'Forward Quality Planner', '');
```

레코드 저장 문제는 없습니다.

```txt
post_seq  |user_seq|post_title                         |post_content|created_at         |updated_at         |parent_seq|
----------+--------+-----------------------------------+------------+-------------------+-------------------+----------+
2147483647|      28|Legacy Accounts Planner            |            |2023-11-21 20:26:25|2023-11-21 20:26:25|          |
         1|      28|Forward Quality Planner            |            |2023-11-21 20:26:25|2023-11-21 20:26:25|2147483647|
```

하지만, 앞으로 게시글 생성을 할 수 없습니다.

## (실패) SQL MODE

auto increment 에서 0을 허용합니다.

```sql
SELECT @@SESSION.SQL_MODE;
SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO";
```

이후 API에서 다음과 같은 쿼리로 DB에 접근하였지만, 적용되지 않았습니다.

```sql
INSERT INTO post
(post_seq, parent_seq, user_seq, post_title, post_content)
VALUES
(0, null, 28, 'Dynamic Program Consultant', '');
```

DB 레벨에서는 적용되었습니다. 즉 API를 거쳐야하는 기능이라면, 적용할 수 없는 방법입니다.

## (성공) 1부터 시작

더이상 어렵게 진행하지 않게, 최상단 게시글 일련번호를 1부터 시작하도록 하였습니다.

## 참고문헌

> https://dev.mysql.com/doc/refman/8.0/en/integer-types.html