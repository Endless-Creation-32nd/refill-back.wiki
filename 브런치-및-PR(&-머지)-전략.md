## Branch 종류
- main
- develop
- feature/issue-(이슈번호)

~공모전으로 인한 인원수 제한으로 백엔드는 혼자 쓸쓸히 개발하지만..~ PR 후 Merge Flow를 따를려고 합니다.

=> `main` : 추 후 배포를 위한 브런치로, 버저닝을 하면서 Merge할 예정    
=> `develop` : 개발 후 병합 되는 브런치    
=> `feature/issue-(이슈번호)` : 각 issue 별로 실제 개발에 들어가는 브런치    
    병합된 브런치는 삭제

## Merge 전략
- 최대한 Issue를 잘게 쪼게서 생성하는것을 기본으로 함.   
- 하나의 issue당 하나의 브런치와 PR
- 1차 MVP(공모전 말, 예상)까지는 Merge Commit
- 1차 MVP이 후 추가 기능 개발시 Squash 