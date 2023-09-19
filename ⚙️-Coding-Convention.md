## 🐣 **파일/폴더 네이밍 컨벤션**

**Components 파일은 파스칼케이스로 작성**

- `Button.jsx`, `Card.jsx`

**Non-components** **파일은 카멜케이스로 구성**

- `debounce.js`,`throttle.js`

**폴더 네이밍은 소문자로만 구성**

- `lib/dom`, `utils/common`


**이미지 파일들은 해당 이미지를 사용하는 main 컴포넌트 `해당폴더명`에 구성(src/assets 내부)**

- `home/card.png`, `detail/logo.svg`


##  🐣 **클래스 네이밍 컨벤션**


**module.css 파일 내에서 클래스명은 최대한 한 단어로 적되, 필요하다면 카멜케이스(camelCase)로 구성한다**

-  `primary` / `camelCase`


## 🐣 **css 컨벤션**

**module.css 파일을 파스칼케이스로 "페이지명 + module.css"로 구성한다**
**@apply로 tailwind 속성을 넣고, 첫번째줄은 레이아웃 관련, 두번째줄은 글씨 관련, 세번째줄은 hover나 after 등 이벤트나 가상요소, 혹은 반응형에 관련하여 작성한다.

- 파일명 : `Home.module.css`

```css
.title {
   @apply mx-5 my-3 bg-gray-200 flex;
   @apply text-lg font-semibold text-red-300;
   @apply hover:text-purple-400 md:text-sm;
}
```



## 🐣 **Javascript 네이밍 컨벤션**



**함수 정의**

- 익명 함수(`anonymous function`)는 화살표 함수로(`arrow function`), 이름 있는 함수(`named function`)는 `function` 키워드로 정의
- 이벤트 리스너 관련 함수는 (`handle~`)로 시작
- 어떤 값을 가져오는 것과 관련된 함수는 (`get~`)로 구성
- 어떤 값을 세팅하는 것과 관련된 함수는 (`set~`)로 구성
- 함수 선언 및 할당시 **화살표 함수**를 기본
- 유틸 함수는 반환하는 값을 기준으로 함수명을 작성
```
// boolean 값을 반환하는 경우 : <has> prefix 사용
const hasEmail = () =>  isLogin ? true : false // isLogin 같이 boolean 값은 <is> prefix 사용

// 데이터에서 추출한 값을 반환하는 경우 : <get> prefix를 사용
const getProductById = (products, id) => products.find(product => product.id === id)

// 데이터로 값을 설정하는 경우 : <set> prefix를 사용
const setProductById = (products, id, newData) => {
  const product = products.find(product => product.id === id);
  if (product) {
    Object.assign(product, newData);
  }
}
```

**중괄호**
```js
if ( ) {
  ...
} else if ( ) {
  ...
} else {
  ...
}

function functionName() {
  ...
}
```
- 원활한 수정과 불필요한 diff 생성을 방지하기 위해 for, if, function 등에서 중괄호는 생략하지 않는다.

**내보내기**
- `export default`를 사용할 것
```js
//ex
function headerContents() {
  return (
    <>
      
    </>
  );
}

export default headerContents;



```
## 🐣 **주석 컨벤션**

- 복잡한 로직 또는 특정 코드가 하는 일에 대해 명확하지 않은 경우 주석을 활용.
- 함수/메서드에 대한 설명, 파라미터 및 반환 값에 대한 정보 등 자세한 주석 작성
![image](https://github.com/FRONTENDSCHOOL6/react-project-7/assets/101504272/972d9f0f-83d5-44b2-b34f-f1fbecbd04d1)