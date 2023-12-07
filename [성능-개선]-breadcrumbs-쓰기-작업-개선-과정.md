> NOTE:
> 
> - 로컬 환경에서 Node.js (v18.17.1) 와 MySQL (v8.0.35)을 직접 설치하였습니다.
> - 게시글을 자동화해서 삽입하였습니다. (depth = 10 설정시, 게시글 10개 생성)
> > WARNING:
> > 
> > 클로저 테이블 방법에서 요구되는 매핑 테이블 삽입 과정에서, 생성 개수와 불일치 발생. 즉, 유실된 것을 감지하였습니다.
> - jest 프레임워크에서 제공하는 처리 시간을 기준으로 측정하였습니다.
> 
> - 쓰기 작업 시나리오는 다음과 같습니다.
>   <table>
>   <tr>
>   <th>수정 작업 시나리오</th>
>   <th>삭제 작업 시나리오</th>
>   </tr>
>   <tr>
>   <td><img src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/717a5a7c-be62-4540-9dee-1e72c5ee342d"/></td>
>   <td><img src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/6286d667-8d2c-4131-ae5c-492256dab48f"/></td>
>   </tr>
>   </table>

## 재귀 쿼리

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

## 클로저 테이블