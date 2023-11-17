**발단**

<img width="320" alt="image" src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/1dcb72c6-2bff-4445-9da6-2e6e138ecb8c">

integration-test 브랜치를 main에 merge 하였다.
merge 이후 merge에 내부 커밋 메시지를 수정하고 싶었다.

두 가지 방법이 떠올랐다.

**적용한 방법**

1. merge 커밋이 생긴 main 브랜치는 이전 상태로 되돌린다 (reflog or reset --hard).
2. integration-test에서 rebase -i 로 커밋 메시지를 수정한다.
3. main 브랜치에서 다시 merge 한다.

**적용하지 못한 방법**

1. merge 커밋과 내부 커밋 메시지 모두 main 브랜치에서 rebase -i로 커밋 메시지를 수정한다. 
    > rebase -i시, 수정할 커밋만 edit 상태로 바꾸면, 다음과 같이 merge 커밋의 모든 내부 커밋들이 merge 커밋 밖으로 나오게 된다.
    > 이로써 중복된 커밋을 확인할 수 있다.
    > 
    > <img width="320" alt="image" src="https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/32758c1f-ba9d-4004-95cd-70a228699715">
