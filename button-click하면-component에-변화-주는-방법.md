컴포넌트 내부의 버튼을 클릭했을 때, 컴포넌트에 변화를 주는 방법을 고민해봤다. 

생각의 발단은 javascript에서 DOM조작하는 방식이 **'click' event가 발생해주면 class가 추가되는 방식**이었으니 react에서도 비슷한 방식으로 쓸 수 있을까? 하는 생각이었다. 

결론적으로 말하면, 가능은 하다. 물론 성능은 잘 모르겠다... 직접적으로 DOM을 조작하지 말라는 말을 본 것 같아서.

1. 컴포넌트 내부의 button에 onClick={함수}를 걸어둔다.
2. setState(bool)을 만들어서 토글을 걸어준다. 
3. toggle이 on 되면 component 안에 className을 달아준다.
4. styled-component를 정의한 sheet로 가서 props.className을 체크한다.

```javascript

// 컴포넌트에서

const App = () => {
    const [state, setState] = useState(false)
    const function = () => {
        setState(true);
        // 현재 코딩에는 여기에 setTimeOut을 써버렸다... 나중에 useEffect로 빼야징
    }

    return (
        <Component className={active? ("active") : null}>
        </Component>
    );

}

// styled-components 구현 파일에서

const Style = styled.div`
    ${(props)=>{
        if(props.clssName === 'active'){
            BLABLABLA~~
        }
    }}
`;
```

