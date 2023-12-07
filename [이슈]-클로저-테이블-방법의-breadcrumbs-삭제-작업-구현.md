## 배경 

데이터 성격을 면밀히 확인하지 못해 발생한 시행착오입니다. 본 작업은 삭제 시나리오에 따라 매핑 테이블 레코드에 변화가 생깁니다.

<table>
<tr>
<th>삭제 시나리오</th>
<th>매핑 테이블 레코드 변화</th>
</tr>
<tr>
<td>
<img src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/342b8447-ce99-4d70-b3f2-603c47d7347a"/>
</td>
<td>
<table>
<tr>
<th>삭제 전</th>
<th>삭제 후</th>
</tr>
<tr>
<td>

```txt
super_seq|sub_seq|
---------+-------+
        1|     21|
       10|     21|

       21|     32|
```
</td>
<td>

```txt
super_seq|sub_seq|
---------+-------+
        1|     10|

       10|     21|
       10|     32|
```
</td>
</tr>
</table>
</td>
</tr>
</table>

시나리오만 확인했을 때, UPDATE vs DELETE 쿼리로 구현이 나눠진다고 생각했고, UPDATE 쿼리 구현을 의도하고 싶었습니다.

## (실패) UPDATE 쿼리

의도한 이유는 다음과 같습니다. 삭제 작업 단위 테스트를 작성할 시, 삭제 이후 데이터 상태를 복구시키기 위한 작업이 필요합니다. 이때, UPDATE 쿼리로 구현하면 삭제 및 복구가 동일한 쿼리를 사용할 수 있기 때문에 의도하였습니다. 하지만, 잘못된 의도였습니다.

- 일련번호 21을 sub_seq로 가지는 레코드를, 일련번호 10으로 UPDATE 하는 쿼리입니다. 쿼리를 실행하면 중복 에러가 발생합니다 (`SQL Error [1062] [23000]: Duplicate entry '10-10' for key 'post_has_closure.PRIMARY'`). 이미 존재하는 일련번호 10의 계층 데이터와 중복되는 것입니다.

  ```sql
  UPDATE
    post_has_closure
  SET
    sub_seq = ${superSeq}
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

- 일련번호 21을 super_seq로 가지는 레코드를, 일련번호 10으로 UPDATE 하는 쿼리입니다. 쿼리를 실행하면 UPDATE 된 레코드는 존재하지 않습니다. 이 또한 존재하는 일련번호 10의 계층 데이터와 중복되는 것입니다.

  ```sql
  UPDATE
    post_has_closure
  SET
    super_seq = ${superSeq}
  WHERE
    super_seq IN (
      SELECT
        TB.sub_seq
      FROM (
        SELECT
          sub_seq
        FROM post_has_closure
        WHERE
          super_seq = ${postSeq}
      ) AS TB
    )
    AND super_seq = ${postSeq};
  ```

즉, 일련번호 32와 10를 잇는 데이터는 이미 존재하므로 본 작업은 불필요했던 것입니다.

## (성공) DELETE 쿼리

의도하고 싶지 않은 이유는 삭제 작업 단위 테스트를 작성할 시, 삭제 및 복구를 서로 다른 쿼리를 사용하기 때문입니다. 하지만, 이 방법을 피할 수 없습니다.

```sql
DELETE
FROM
  post_has_closure
WHERE
  super_seq = ${postSeq}
  OR sub_seq = ${postSeq};
```