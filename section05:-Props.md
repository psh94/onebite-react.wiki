Props

비슷한 버튼 여러개가 필요하다고 해보자.

같은 버튼에 값만 다르게...

원하는 값 전달할 수 있는 기능 -> Props

```
const Button = () => {
    return (
        <button>클릭</button>
    );
};

export default Button;
```

```
import './App.css';
import Header from "./components/Header.jsx";
import Main from './components/Main.jsx';
import Footer from './components/Footer.jsx';
import Button from './components/Button.jsx';

function App() {
  return (
    <>
      <Button text={"메일"} color={"red"}/>
      <Button text={"카페"}/>
      <Button text={"블로그"}/>
    </>
  )
}

export default App;
```

각 메일, 카페, 블로그 버튼이 보일 것이다. <br>

```

const Button = (props) => {
    console.log(props);
    return (
        <button>클릭</button>
    );
};

export default Button;

```

```
const Button = (props) => {
    console.log(props);
    return (
        <button style={{color:props.color}}>
            {props.text}
        </button>
    );
};

export default Button;
```
메일 버튼은 빨간색으로 스타일을 바꿔보자.



```

const Button = (props) => {
    console.log(props);
    return (
        <button style={{color:props.color}}>
            {props.text} - {props.color}
        </button>
    );
};

export default Button;

```
버튼 뒤에 무슨 색상인지 나오도록 해보자.

```
const Button = (props) => {
    console.log(props);
    return (
        <button style={{color:props.color}}>
            {props.text} - {props.color.toUpperCase()}
        </button>
    );
};

export default Button;
```
무조건 color가 들어올거라고 생각하면 위험하다! <br>

없을때 기본값 설정(컬러 기본값을 검은색으로 해보자)<br>

props를 나눈다.

```
const Button = ({text,color = "black"}) => {
    return (
        <button style={{color:color}}>
            {text} - {color.toUpperCase()}
        </button>
    );
};

export default Button;
```

여러가지 props를 보내야 한다면?


```
import './App.css';
import Header from "./components/Header.jsx";
import Main from './components/Main.jsx';
import Footer from './components/Footer.jsx';
import Button from './components/Button.jsx';

function App() {
  const buttonProps = {
    text:"메일",
    color:"red",
    a: 1,
    b: 2,
    c: 3,
  };
  return (
    <>
      <Button {...buttonProps}/>
      <Button text={"카페"}/>
      <Button text={"블로그"}/>
    </>
  )
}

export default App;
```
이렇게 하면 여러 요소를 비교적 편하게 입력할 수 있다. <br>
<br>


Props는 html요소, react component도 전달 가능하다.

```
import './App.css';
import Header from "./components/Header.jsx";
import Main from './components/Main.jsx';
import Footer from './components/Footer.jsx';
import Button from './components/Button.jsx';

function App() {
  const buttonProps = {
    text:"메일",
    color:"red",
    a: 1,
    b: 2,
    c: 3,
  };
  return (
    <>
      <Button {...buttonProps}/>
      <Button text={"카페"}/>
      <Button text={"블로그"}>
          <div>자식 요소</div>
	  <Header/>
      </Button>
    </>
  )
}

export default App;
```
블로그의 자식으로 <div>태그와 Header 컴포넌트를 넣었다.
```
const Button = ({children, text,color = "black"}) => {
    return (
        <button style={{color:color}}>
            {text} - {color.toUpperCase()}
            {children}
        </button>
    );
};
export default Button;
```
children으로 받아서 입력!