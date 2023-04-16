### 유효성 검사
- 기존에는 사용자가 해당 페이지에 들어가면 에러메세지가 바로 보였다. 
- 이러한 UX는 사용자에게 제촉을 하는 것 처럼 보인다고 한다, 어떠한 서비스에도 들어가자마자 에러메시지가 뜨는 경우는 없다고 판단해 버튼을 누르면 에러메세지가 뜨게 수정하기로 했다. <br/>
![image](https://user-images.githubusercontent.com/105590167/227927344-061581e0-4d57-48e1-8abf-a294a77690f8.png) <br/>
---
![image](https://user-images.githubusercontent.com/105590167/227927482-8345fd39-a629-49da-beed-4de882c930ad.png) <br/>
코드를 보면 현재 유효성 검사, 에러메시지를 상태관리를 하고 있는데 이는 너무 복잡하고 코드의 추적이 어렵다고 판단했다. <br/>
![image](https://user-images.githubusercontent.com/105590167/228931725-bea5a038-fc93-463e-9601-3db4212eb08b.png) <br/>
해서 유효성 검사하는 로직을 수정했다. 성능 개선을 위해 useMemo 훅을 사용했고, errors를 useState로 상태관리를 했다. <br/>
![image](https://user-images.githubusercontent.com/105590167/228972521-1bf742fe-7310-4562-979f-492659a12965.png) <br/>
![image](https://user-images.githubusercontent.com/105590167/228973315-c00307c1-7e4b-4585-9946-f930fe395f05.png) <br/>
또한 기존에는 label이 아닌 div를 사용해 소제목을 눌러도 아무 반응이 없었지만 현재는 소제목(이메일, 비밀번호, 이름 등...)을 누르면 input창이 focus가 되게 만들고 사용자가 input에 값을 입력하고 잘못해 새로고침을 눌렀을 때 값을 다시 입력해야하는 부분을 고려해 localStorage에 담아 기억할 수 있도록 했다.
![image](https://user-images.githubusercontent.com/105590167/228973468-23db75d8-d005-404e-8577-7b03ae8453e1.png)


-채운

