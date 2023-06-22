# 🤼‍♀️ Git branch 전략

## Branch Naming Convention
```
feat/{Issue_number}

ex. feat/#1
```

<br>

## Git Flow
```
main : 제품으로 출시될 수 있는 브랜치
dev : 다음 출시 버전을 개발하는 브랜치
feat : 기능을 개발하는 브랜치
stage : 이번 출시 버전을 준비하는 브랜치
hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치
```

- develop - feature 브렌치간 머지
  - Squash and Merge가 유용합니다.
  - feature의 복잡하고 지저분한 커밋 히스토리를 모두 묶어 완전 새로운 커밋으로 develop 브렌치에 추가하여, develop 브렌치에서 독자적으로 관리할 수 있기 때문입니다.
  - 일반적으로 머지 후에 feature 브렌치를 삭제해버리는 점을 떠올려 보면, feature 브렌치의 커밋 히스토리를 모두 develop 브렌치에 직접 연관 지어 남길 필요가 없습니다.

- main-develop 브렌치간 머지
  - Rebase and Merge가 유용합니다.
  - develop의 내용을 main에 추가할 때에는 별도의 새로운 커밋을 생성할 이유가 없기 때문입니다.

- hotfix - develop, hotfix - main 브렌치간 머지
  - Merge 또는 Squash and Merge 모두 유용합니다.
  - 때에 따라 골라 사용하면 좋을 것 같습니다.
  - hotfix 브렌치 작업의 각 커밋 히스토리가 모두 남아야 하는 경우 Merge, 필요 없는 경우 Squash and Merge를 사용하면 됩니다.

<br>

## 📌 Reference
- [우아한형제들 기술블로그: 우린 Git-flow를 사용하고 있어요](https://techblog.woowahan.com/2553/)
- [GitHub의 Merge, Squash and Merge, Rebase and Merge 정확히 이해하기](https://meetup.nhncloud.com/posts/122)