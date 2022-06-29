코드 들여쓰기!!    


## Git & Github
Git Flow 방식 사용   
에러가 나는 지 확인 한 후 commit, PR하기   
불필요한 주석, console.log가 있는지 확인 한 후 커밋   


## 커밋 메시지 룰
추가 : 새로운 기능 추가   
수정 : 코드를 수정한 경우 (JS => TS)   
오류수정 : 버그 수정   
스타일 변경 : css style code 수정   
기능개선 : 코드 리팩토링    
pull : pull   


## redux   
클라이언트 관리 데이터(클라이언트 상태)는 redux를 사용하여 관리   
action : const SET_LOGIN = "user/SET_LOGIN" 형태로 작성   
액션 생성함수 parameter는 payload   
   
## react-query   
server와 통신하여 관리하는 데이터(서버 상태)는 react-query 사용     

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

## code review
석우 => 대균   
대균 => 용우   
용우 => 석우   

code convention 오류 적발시 1회 경고