## 배경

main 브랜치에서 분기한 B 브랜치의 작업을 마쳤고, main에 merge 하였습니다. 

![image](https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/d0435b07-0ffc-4fb6-bf06-13e1c4fd1ce4)

<br/>

merge 이후, merge 커밋에 포함된 커밋들 중 최근 커밋 메시지를 수정하고 싶었습니다.

## (성공) main과 분기된 브랜치 모두 수정

1. main 브랜치를 merge 커밋 이전 상태로 되돌립니다.
2. B 브랜치에서 `git rebase -i HEAD~1` 을 입력합니다. HEAD~1은 해당 브랜치의 최근 커밋을 의미합니다. 
3. B 브랜치에서 커밋의 상태를 reword 로 변경후, 커밋 메시지를 수정합니다.
4. main 브랜치에서 다시 B 브랜치를 merge 합니다.

## (실패) main 브랜치만 수정

1. main 브랜치에서 `git rebase -i HEAD~1` 을 입력합니다. main 브랜치에서 최근 커밋은 merge 커밋입니다.
2. git rebase -i 내부에서 merge 커밋에 포함된 커밋들을 확인할 수 있습니다. 이중 최근 커밋만 상태를 reword로 변경후, 커밋 메시지를 수정합니다.
3. 다음과 같은 현상이 발생했습니다.
    - merge 커밋은 사라졌습니다.
    - merge 커밋에 포함된 커밋들이 merge 커밋 밖으로 나오게 되었습니다. 이때, 커밋 날짜는 동일해도 커밋 해시가 바뀌게 됩니다.

![image](https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/0aa65d6a-bf57-48b6-859f-ebe2521aebb2)

## (성공) main 브랜치만 수정

1. main 브랜치에서 `git rebase -i --rebase-merges HEAD~1` 을 입력합니다. 
2. git rebase -i 내부에서 merge 커밋에 포함된 커밋들을 확인할 수 있습니다. 이중 최근 커밋만 상태를 reword로 변경후, 커밋 메시지를 수정합니다.
3. merge 커밋에 포함된 최근 커밋 메시지가 수정되었고, merge 커밋도 유지되어있습니다.

![image](https://github.com/yongki150/wanted-pre-onboarding-backend/assets/53007747/5b8d18b8-4351-46de-8cd1-60d5ffc72680)

## 참고문헌

> https://stackoverflow.com/questions/9930637/edit-a-merge-commit-with-git-rebase
