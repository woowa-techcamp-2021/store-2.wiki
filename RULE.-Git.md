## 코드 리뷰

> 정기적인 PR 리뷰 시간 : 데일리 스크럼 후

### PR 리뷰 시 볼 것

- **UI** 틀어지는 부분 있는지
- **버그**가 있는지
- **코드 퀄리티 (좋은점/개선점)**
- 불필요한 **주석, 콘솔 로그**가 있는지
- **오타**가 있는지

## 커밋 컨벤션

- 한글
- 커밋에서 feature의 단위 : 이슈보다 더 작은 기능 단위

```
Summary : Commit타입: 내용
Description : 상세한 내용 설명
```

| Commit 종류         | Commit 타입 |
|--------------------|------------|
| New Feature        | feat:     |
| Style / Mark up    | style:    |
| Bug Fix            | fix:      |
| Refactor Code      | refactor:  |
| Build / Package Update | chore:     |
| Working In Process | wip:       |
| Documentation      | docs:      |

## 브랜치 네이밍 컨벤션

[태그명]/[이슈번호]

> ex) feature/#12

- main, dev, feature, fix, refactor, release
- 이슈 한 개 당 하나의 브랜치
- 이슈 close 후에는 브랜치 삭제

## 배포 시기

- 매일 밤 main으로 merge
- GitHub Action을 통한 자동 배포
