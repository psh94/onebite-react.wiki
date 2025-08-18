State로 사용자 입력 관리하기2

```
import { useState } from "react";
// 간단한 회원가입 폼
//1. 이름
//2. 생년월일
//3. 국적
//4. 자기소개
const Register = () => {

    const [name, setName] = useState("이름");
    const [birth, setBirth] = useState("");
    const [country, setCountry] = useState("");
    const [bio, setBio] = useState("");

    const onChangeName = (e) => {
        setName(e.target.value);
    };
    const onChangeBirth = (e) => {
        setBirth(e.target.value);
    };

    const onChangeCountry = (e) => {
        setCountry(e.target.value);
    };

    const onChangeBio = (e) => {
        setBio(e.target.value);
    }

    return (
        <div>
            <div>
                <input 
                    value={name}
                    onChange={onChangeName} 
                    placeholder={"이름"} 
                />
            </div>
            <div>
                <input 
                    value={birth}
                    onChange={onChangeBirth} 
                    type="date" 
                />
            </div>
            <div>
                <select value={country} onChange={onChangeCountry}>
                    <option></option>
                    <option value = "kr">한국</option>
                    <option value = "us">미국</option>
                    <option value = "uk">영국</option>
                </select>
                {country}
            </div>

            <div>
                <textarea value={bio} onChange={onChangeBio} />
                {bio}
            </div>
        </div>
    );
};

export default Register;
```
어라? 비슷한 부분이 엄청 많은데?


```
import { useState } from "react";
// 간단한 회원가입 폼
//1. 이름
//2. 생년월일
//3. 국적
//4. 자기소개
const Register = () => {

    const [input, setInput] = useState({
        name:"",
        birth:"",           -----> input의 초기값
        country:"",
        bio:""
    });

    const onChange = (e) => {
        setInput({
            ...input, // 기존 input 객체의 모든 값 유지
            [e.target.name]: e.target.value, // 바뀐 값만 덮어씀
        })
    }


    return (
        <div>
            <div>
                <input 
                name="name"                ----> name의 값만 바뀜
                    value={input.name}
                    onChange={onChange} 
                    placeholder={"이름"} 
                />
            </div>
            <div>
                <input 
                name="birth"
                    value={input.birth}
                    onChange={onChange} 
                    type="date" 
                />
            </div>
            <div>
                <select
                name="country"
                 value={input.country}
                 onChange={onChange}>
                    <option></option>
                    <option value = "kr">한국</option>
                    <option value = "us">미국</option>
                    <option value = "uk">영국</option>
                </select>
            </div>

            <div>
                <textarea
                name="bio"
                 value={input.bio}
                 onChange={onChange} />
            </div>
        </div>
    );
};

export default Register;
```

여기서 [e.target.name]은 자바스크립트에서 동적으로 키를 선택하는 문법

여러개의 이벤트 핸들러로 하나의 통합된 이벤트 핸들러로