컴포넌트 첫글자 대문자

함수 컴포넌트
```
function Xxx () {
        ...
}
```
```
const Xxx = () => {
        ...
}
```




부모 컴포넌트
App.jsx

자식 컴포넌트
Main.jsx, Header.jsx, Footer.jsx ...

main.jsx에 나타내주는 컴포넌트
App.jsx -> root 컴포넌트


<br>
<br>

자식 컴포넌트 분리

Header.jsx
```
const Header = () => {
  return (
    <header>
      <h1>header</h1>
    </header>
  )
}

export default Header;
```

App.jsx
```
import './App.css';
import Header from "./components/Header.jsx";


function App() {
  return (
    <>
      <Header />
      <h1> 안녕 리액트</h1>
    </>
  );
};

export default App;
```


Main, Footer 컴포넌트도 추가해보자
```
const Main = () => {
    return (
        <main>
            <h1>main</h1>
        </main>
    );
};

export default Main;
```
```
const Footer = () => {
    return (
        <footer>
            <h1>footer</h1>
        </footer>
    );
};

export default Footer;
```

```
import './App.css';
import Header from "./components/Header.jsx";
import Main from './components/Main.jsx';
import Footer from './components/Footer.jsx';


function App() {
  return (
    <>
      <Header />
      <Main />
      <Footer />
    </>
  )
}

export default App
```
