## 배경 

<table>
<tr>
<th>삭제 시나리오</th>
<th>매핑 테이블 레코드 변화</th>
</tr>
<tr>
<td>
<img src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/6286d667-8d2c-4131-ae5c-492256dab48f"/>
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

## (실패) UPDATE

의도한 이유는 다음과 같습니다. 삭제 작업 단위 테스트를 작성할 시, 삭제 이후 데이터 상태를 복구시키기 위한 작업이 필요합니다. 이때, UPDATE 쿼리로 구현하면 삭제 및 복구가 동일한 쿼리를 사용할 수 있기 때문에 의도하였습니다. 하지만, 의도대로 쿼리가 만들어지지 않아 실패한 방법입니다.

- 게시글 일련번호(21)가 sub_seq인 레코드를 게시글 일련번호(10)으로 UPDATE 하는 쿼리입니다.

  ```sql
  ```

- 게시글 일련번호(21)가 super_seq인 레코드를 게시글 일련번호(10)으로 UPDATE 하는 쿼리입니다.

  ```sql
  ```

## (성공) DELETE

의도하고 싶지 않은 이유는 삭제 작업 단위 테스트를 작성할 시, 삭제 및 복구를 서로 다른 쿼리를 사용하기 때문입니다. 하지만, 간결한 쿼리 사용으로 구현이 쉬워지며 성공한 방법입니다.

```sql
DELETE
FROM
  post_has_closure
WHERE
  super_seq = ${postSeq}
  OR sub_seq = ${postSeq};
```