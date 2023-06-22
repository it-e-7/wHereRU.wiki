그라운드 룰
- 9시 스크럼 각자 2분 넘어가지 않게
   1. 어제 뭐 했는지
   2. 오늘 뭐 할건지
   3. 어려운거 있었으면 공유 (해결방법도 ok)
- 막히는거 있으면 고민(코드 읽어보기) - 구글 검색(10분 넘기기x) - 물어보기
- 눈치보면서 남지 말자


깃 룰
- branch 관리를 각자 이름으로 기능별로 x
- commit 단위는 작게
- main(master)
  - 각자 이름 브랜치로 commit
  1. 하루 안에 기능 개발 끝내서 pr
  2. 하루 단위로 pr
  3. conflict 해결은 github pr페이지에서
  4. push는 branch, PR은 master

- 기능 단위는 이슈로 관리 
- 스토리보드 작성 이후에 github issue 등록
- 라벨 필요 없음
- PR 제목 앞에 
  - [FEAT] : 신규 기능 개발
  - [BUG] : 버그 해결
  - [STYLE] : 스타일 수정 (UI)
  - [REFACTOR] : 코드 수정
- Class명 PascalCase
- xml은 snake_case
- 코틀린 코드는 camelCase
- 처음엔 val로 작성, 에러 나면 수정