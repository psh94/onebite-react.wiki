<h3>JSX와 UI 적용<h3>

HTML을 리턴한다 ? JS는 오류로 인식한다!

그러나 JSX에서는 적법하다고 판단한다.

JSX(Javascript Extentions)

JS와 HTML 혼용 가능해진다!


```
const Main = () => {
    const number = 10;

    return (
        <main>
            <h1>main</h1>
            <h2>{number % 2 === 0 ? "짝수" : "홀수"}</h2>
        </main>
    );
};

export default Main;
```
<br>
<br>

<b>주의사항</b>
1. 중괄호 내부에는 Javascript 표현식만 넣을 수 있다.
---> 중괄호 안에 for문 if문 안돼!

2. 숫자, 문자열, 배열 값만 렌더링 된다. <br>
---> 
{true}, {undefined},
{null} 
안돼!
<br>
객체값 그대로는 안된다.


```
obj = {a:1};
{obj} 안돼! {obj.a}는 가능!
```
<br>

3.모든 태그는 닫혀있어야 한다.
<br>
4. 최상위 태그는 반드시 하나여야만 한다.
```
<div></div>
<main>
  ...
</main>
```
이러면 안된다.

마땅한 태그가 없으면 그냥 <> </>로만 묶어줘도 된다.




```
const Main = () => {
    const user = {
        name: "park",
        isLogin: false,
    };
    
    return <>
    {user.isLogin? <div>로그아웃</div> : <div>로그인</div>}
    </>;
};

export default Main;

```


css 적용

```
const Main = () => {
    const user = {
        name: "park",
        isLogin: true,
    };

    if(user.isLogin){
        return <div style={{
            backgroundColor: "red"
        }}>로그아웃</div>;
    } else {
        return <div>로그인</div>;
    }

};

export default Main;
```

일반 css처럼 background-color이 아닌 카멜케이스로 backgroundColor

근데 많아지면 복잡해지겠지?

그러니까 Main.css를 만들어서 적용하자

```
.logout{
    background-color: red;
    border-bottom: 5px solid green;
}
```

```
import "./Main.css";

const Main = () => {
    const user = {
        name: "park",
        isLogin: true,
    };

    if(user.isLogin){
        return <div className="logout">로그아웃</div>;
    } else {
        return <div>로그인</div>;
    }

};

export default Main;
```

JS의 예약어인 class는 못쓴다. className으로 쓰자.

