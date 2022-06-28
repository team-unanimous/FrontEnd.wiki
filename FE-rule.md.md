코드 들여쓰기!!    


## Git & Github
Git Flow 방식 사용   
에러가 나는 지 확인 한 후 commit, PR하기   
불필요한 주석, console.log가 있는지 확인 한 후 커밋   


## 커밋 메시지 룰
add : 새로운 기능 추가
edit : 코드를 수정한 경우 (JS => TS)   
fix : 버그 수정   
style edit : css style code 수정   
refactor : 코드 리팩토링   
PR : pull request   


## redux   
action : const SET_LOGIN = "user/SET_LOGIN" 형태로 작성   
thunk : 함수 이름 앞에 __ 붙이기   

thunk 함수   
`export const __함수이름 = () => {   
	return async function (dispatch, getState){   
		어쩌고   
	}   
}`

액션 생성함수 parameter는 payload   


## styled-components   
컴포넌트 이름 앞에 St 붙이기   


## 코드 순서
import package   
import components / element   
import redux / api   
const dispatch = useDispatch();   
const [state, useState] = useState();   
const result = useSelector(state ⇒ state.reducer.action)   
useEffect   
return ()   
styled-component   


## CSS 순서   
position      
display   
width/height   
margin/padding   
color 관련   
text 관련   
tranform, transition, animation   
기타   
