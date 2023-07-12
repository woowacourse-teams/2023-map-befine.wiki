## FE 코드 컨벤션

<br />

`괜찮을지도 JavaScript Style Guide`는 [Airbnb JavaScrpit Style Guide](https://github.com/airbnb/javascript#airbnb-javascript-style-guide-)를 기준으로 작성되었습니다.

`Airbnb JavaScrpit Style Guide`와 다른 부분, 추가적인 부분을 아래 명시합니다.

**기존 내용과 다른 부분**은 제목에 목차를 명시, **새로 추가된 부분**은 ✅  를 표기하였습니다.

<br />

***

<br />

## ✅ 변수

- 사용하지 않는 변수는 _ 로 네이밍한다.
    
    ```jsx
    // bad
    const neverUsing = 10;
    
    // good
    const _ = 10;
    ```
    
- Boolean 타입 변수는 `is` ,`has` 과 같은 prefix를 붙인다.
    
    ```jsx
    // bad
    const open = true;
    
    // good
    const isOpen = true;
    ```
    
<br />

## ✅ 함수

- 함수 이름은 동사로 시작해야한다.
    
    ```jsx
    // bad
    const validationName = () => {};
    
    // good
    const validateName = () => {};
    ```
    
- 라우터 (페이지 이동) 함수 한정으로 to, with, from 과 같은 단어를 사용해서 네이밍한다.
    
    ```jsx
    // bad
    const routeHome = () => {};
    
    // good
    const goToHome = () => {};
    ```
    
- event Handler에서 props는 on<…>, 메소드 자체도 on<…>으로 통일하여 네이밍한다.
    
    ```jsx
    // BAD 👎
    <Comp handleClick = {clickButton} />
    
    // GOOD 👍
    <Comp onClick = {onClick} />
    ```
    
- 인라인 함수는 가능하면 사용하지 않는다.
    
    ```jsx
    // bad
    <Comp onClick={(e) => {}} />
    
    // good
    <Comp onClick={onClickMap} />
    ```
    
<br />

## ✅ 타입

- 일반적인 타입은 interface를 사용하여 선언한다. type은 유니온과 같은 상황에서 사용한다.
    
    ```tsx
    // bad
    type CompProps = {};
    
    // good
    interface CompProps {}
    ```
    
- Props의 타입 or interface는 `컴포넌트명` + `Props`로 해당 컴포넌트 최상단에 정의합니다.
    
    ```tsx
    // BAD
    interface Props {...}
    
    // GOOD
    interface MayBeFineProps {...}
    ```
    
- hook인 경우 ⇒ use<…>Props , 커스텀 훅의 파라미터 타입을 지정할 때 props 접미사를 붙인다.
    
    ```jsx
    interface UseLocalStorageProps {}
    
    const useLocalStorage = () => {}
    ```
    
- 제너릭은 T, V 와 같이 하나의 글자로만 사용한다.
    
    ```tsx
    const exam = <T>() => { return data: T }
    ```
    
<br />

## ✅ 컴포넌트

- 컴포넌트는 화살표 함수로 작성하고 `export default`로 내보낸다.
    
    ```tsx
    const Component = () => {};
    
    export default Component;
    ```
    
<br />

## ✅ 파일 네이밍

- 리액트 컴포넌트를 정의한 파일은 파스칼 케이스로 적는다.
    
    ```tsx
    // file name
    CartComponent.tsx
    ```
    
- 리액트 컴포넌트는 .tsx로 컴포넌트가 아닌 것들은 .ts로 정의한다.
    
    ```tsx
    // file name
    useCart.ts
    ```
    
<br />

## ✅ Style

- 레이아웃은 `margin` 으로 스타일링 한다.
    
    ```tsx
    // bad
    comp-root {
      padding: 12px;
    }
    
    // good
    comp-root {
      margin: 12px;
    }
    ```
    
- 공통으로 사용하는 Color 와 Font 는 변수로 만들어 사용한다.
    
    ```css
    // bad
    border : solid 1px #ffffff
    
    // good
    border : solid 1px var(--primary-color)
    ```
    
    ```jsx
    // best
    border : solid 1px ${(theme) => theme.color.primary}
    ```
    
<br />

## ✅ 이터레이터

- `for-in`이나 `for-of`같은 루프 대신 자바스크립트의 고차함수를 사용

    ```ts
    // bad
    let sum = 0;
    for (let num of numbers) {
      sum += num;
    }
    sum === 15;

    // good
    let sum = 0;
    numbers.forEach((num) => {
      sum += num;
    });
    sum === 15;

    // best (use the functional force)
    const sum = numbers.reduce((total, num) => total + num, 0);
    sum === 15;
    ```