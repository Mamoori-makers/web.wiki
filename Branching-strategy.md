## Branches
### main `[Infinite Lifetime]`
- 사용자에게 배포된 코드를 관리하는 브랜치
- PR이 머지되어 변경사항이 생기면 GitHub Actions를 통해 CI 과정을 거치고, 문제가 없으면 CD 과정을 거쳐 배포한다. 
- Sementic Versioning에 따라 Tag를 붙여서 release 이력을 관리한다. 

### feature, refactor, fix `[Short Lifetime]`
- main 브랜치에서 분기된다.
- 출시를 하기 위해 main에 PR을 보내면 머지될 수 있다. 
- Example
	- feature/#15-login
	- refactor/#30-community-page
	- fix/#54-navbar-bug

## Pull Request Rule
- feature, refactor, fix 작업 후 main 브랜치로 merge해야 할 때 PR을 연다. 