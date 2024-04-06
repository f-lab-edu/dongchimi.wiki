## Git Message
### Git Push Message Convention
Remote 저장소에 push 할 때 아래 메세지 convention을 따릅니다.
[${type} {version}] {message}

### Git Type
feat: feature branch에서 기능 개발, 환경 추가 시 
fix: feature 기능에 대해서 버그 내용 push
refactor: 기능 개발 후 코드 리팩토링에 대한 코드를 push
test: 테스트 코드 작성

## Branch 전략

### main
- 제품을 출시하는 버전을 관리하는 브랜치입니다.

### develop
- 다음 버전을 출시하기 위한 브랜치입니다.

### feature/#{issue}
- 기능 개발을 위한 브랜치로, 각각의 이슈나 기능에 대한 작업을 진행합니다.

### hotfix
- 출시된 제품에서 발생한 버그를 수정하는 브랜치입니다.