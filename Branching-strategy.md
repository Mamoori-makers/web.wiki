## Branches
### main [Infinite Lifetime]
- 사용자에게 배포된 코드를 관리하는 브랜치
- Tag를 붙여서 release 이력을 관리한다. 

### feature, refactor, fix [Short Lifetime]
- main 브랜치에서 분기된다.
- 출시를 하기 위해 main에 PR을 보내면 머지될 수 있다. 
- Example
	- feature/#15-login
	- refactor/#30-community-page
	- fix/#54-navbar-bug

## Pull Request Rule
- feature, refactor, fix 작업 후 main 브랜치로 merge해야 할 때 PR을 연다. 