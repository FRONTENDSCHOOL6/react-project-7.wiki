<aside>
🥕 **네이밍 컨벤션**

</aside>

**폴더 네이밍은 소문자로만 구성되어야 한다**

- `lib/dom`, `utils/common`

**유틸함수** **파일은 카멜케이스로만 구성되어야 한다**

- `typeOf.js`,`bindEvent.js`

**컴포넌트 파일은 파스칼케이스로만 구성되어야 한다**

- `Button.jsx`, `Card.jsx`

**이미지 파일들은 해당 이미지를 사용하는 main 컴포넌트 `해당폴더명` 내부에 구성되어야 한다(src/assets 내부)**

- `home/card.png`, `detaii/logo.svg`

<aside>
🥕 **클래스 네이밍 컨벤션**

</aside>

**module.css 파일 내에서 클래스명은 최대한 한 단어로 적되, 필요하다면 케밥케이스로 구성한다**

- `kebab-case`

<aside>
🥕 **Javascript 네이밍 컨벤션**

</aside>

**함수 정의**

- 익명 함수(`anonymous function`)는 화살표 함수로(`arrow function`), 이름 있는 함수(`named function`)는 `function` 키워드로 정의
- 이벤트 리스너 관련 함수는 (`handle~`)로 시작되어야 한다
- 어떤 값을 가져오는 것과 관련된 함수는 (`get~`)로 구성되어야 한다
- 어떤 값을 세팅하는 것과 관련된 함수는 (`set~`)로 구성되어야 한다
- 함수 선언 및 할당시 **화살표 함수**를 기본으로 한다

**Boolean**

- `Boolean`값은 전부 `is~`으로 구성되어야 한다