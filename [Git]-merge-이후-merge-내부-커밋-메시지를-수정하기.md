## 배경

main 브랜치에서 분기한 integration-test 브랜치의 작업을 마쳤고, main에 merge 하였습니다. 

  <img width="320" alt="image" src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/1dcb72c6-2bff-4445-9da6-2e6e138ecb8c">

<br/>

merge 이후, merge 내부 커밋 메시지를 수정하고 싶었습니다.

## 적용한 방법

1. main 브랜치를 merge 커밋 이전 상태로 되돌립니다 (reflog or reset --hard).
2. integration-test 브랜치에서 rebase -i 로 커밋 메시지를 수정합니다.
3. main 브랜치에서 다시 merge 합니다.

## 적용하지 못한 방법

1. main 브랜치에서 merge 내부 커밋 메시지를 수정합니다 (rebase -i).
2. 수정할 커밋 하나만 reword 상태로 바꿔도, merge 내부 커밋들이 모두 merge 커밋 밖으로 나오게 됩니다. 즉, 중복된 커밋이 생성됩니다.
    > <br/>
    > <img width="320" alt="image" src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/32758c1f-ba9d-4004-95cd-70a228699715">
