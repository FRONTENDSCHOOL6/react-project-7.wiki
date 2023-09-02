## :tada: Template

```
<type>: <subject>  // => 제목
----------------------------- <한 줄 띄움 엔터>
<body>             // => 본문
----------------------------- <한 줄 띄움 엔터>
<footer>           // => 꼬리말
```


* `type` : 아래 테이블을 이용해 의도를 명확하게 담을 것 <br>
* `subject` : 최대 50글자 이내, 마침표는 사용 여부 알아서  <br>
* `body` : 긴 설명시 작성한다. 어떻게 했는지가 아닌, 무엇을 왜 했는지 작성한다.  <br>
* `footer` : issue tracker ID를 명시하고 싶은 경우 작성한다. (권장) 

## :tada: 예시

```
Markup:  EUID App UI board 메인 페이지 마크업 구조 변경

메인 페이지 Q&A 게시판 언어 카테고리별 구분 게시글 리스트 마크업 초안 입니다
             
fixes: 추후 요구 사항반영 및 자바스크립트 적용으로 구조 변경 가능성 있음
```

```
Feat: EUID App UI main 메인(홈) 페이지 JS 초안
    
메인(홈) 페이지의 Carousel 부분에 Swiper.js를 활용하여, 슬라이드 기능을 만들었습니다.

이전, 다음 버튼 클릭시 해당 슬라이드를 넣고, 자동으로 흘러가는 autoplay, 그리고 pagination을 일부 커스텀하였습니다.

추가적으로, 각 이듬 홈페이지의 일부분을 발췌하여 dataset을 만들었고, 이를 서버에서 렌더링하여 클라이언트에서 받아오게 했습니다. 마지막으로, 각 자세히 보기 버튼을 누를 시, 실제 이듬 홈페이지로 연결했습니다.
    
fixes: 추후 요구 사항반영 및 기능 추가로 구조 변경 가능성 있음
Related to #7, #35
```


## :tada: 작성 가이드
- 커밋과 동시에 작성 금지
~~git commit -m "message~~" X <br>
=> `git commit` 후 `nvm` 에서 메시지 작성!

- 작업 중간에 develop 브랜치 업데이트 시 동기화 방법
  1. `git stash`
  2. `git switch develop`
  3. `git pull upstream develop` 
  4. `git switch <작업 branch>`
  5. `git stash pop` 
  6. `git merge develop`

## :tada: Subject 

제목은 최대 50글자까지 아래에 작성 <br>
 ex) _Feat: Add Key mapping_



## :tada: body 

본문은 아래에 작성  

## :tada: footer  

꼬릿말은 아래에 작성 <br>
ex) _Github issue #23_

## :books: --- COMMIT END ---  
| 타입        | 설명                                         | 예시                    |
|------------|---------------------------------------------|------------------------|
| feat       | 새로운 기능 추가                             | Feat: Add Key mapping  |
| fix        | 버그 수정                                    | Fix: Handle null pointer exception  |
| refactor   | 코드 리팩토링                                 | Refactor: Improve code structure  |
| markup     | 마크업 (HTML) 변경                           | Markup: Update index.html  |
| design     | 사용자 UI 디자인 변경                        | Design: Update button styles  |
| comment    | 필요한 주석 추가 및 변경                     | Comment: Add comments to explain logic  |
| style      | 코드 형식, 세미콜론 추가 등 스타일 변경        | Style: Format code according to style guide  |
| docs       | 문서 수정                                    | Docs: Update README with new instructions  |
| test       | 테스트 코드 추가, 수정, 삭제                  | Test: Add unit tests for authentication  |
| chore      | 빌드 스크립트 수정, 패키지 매니저 변경 등     | Chore: Update dependencies  |
| init       | 초기 생성                                    | Init: Create new project  |
| rename     | 파일 혹은 폴더명 수정 또는 이동 작업         | Rename: Rename utils.py to helpers.py  |
| remove     | 파일 삭제                                    | Remove: Delete obsolete file  |
| sync     | 팀원들과 동기화                                    | Sync: Pull and Merge  |

:cocktail: **꼬리말 (Optional)**:
* Fixes: 아직 해결되지 않은 이슈 수정 중일 때 사용
* Resolves: 이슈 해결 시 사용
* Ref: 참고할 이슈가 있을 때 사용
* Related to: 해당 커밋과 관련된 이슈번호 (아직 해결되지 않은 경우)

:cocktail: **예시**:
`Fixes: #47 Related to: #32, #21`
