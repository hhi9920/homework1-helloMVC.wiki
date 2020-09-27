# 웹프레임워크 수업 HomeWork1-helloMVC
제공된 hw1-helloMVC를 활용하여 로기인 기능에 회원가입(Register) 기능을 추가하였습니다.
회원가입 후 로그인이 가능하게됩니다.
<h6>추가한 기능 및 코드에 대한 설명입니다</h6>

***

## 추가한 코드 (총 3개의 파일)
1. src- controller에 DoRegister.java
2. Webcontent-View에 registerForm.jsp
3. Webcontent-View에 registerSuccess.jsp

### DoRegister.java
* 회원가입을 위한 registerForm.jsp에서 입력된 정보들을 getParameter로 받아옵니다.
* Customer생성자를 통해 customer 객체를 만들고 받아온 정보들을 customer에 저장해줍니다.
* getInstance()를 통해 Customerservice 객체를 생성하고 addCustomer로 Customer에 저장된 정보들을 인스턴스에 추가합니다.
* 인스턴스를 추가한 후 registerSuccess.jsp로 페이지를 이동하여 회원가입이 정상적으로 이루어진 것을 확인할 수 있습니다.

***


### registerForm.jsp
* 회원가입을 위한 폼 작성 페이지입니다.
* 사용자는 Id,Password,Name,Gender,Email 정보를 입력한 후 submit 버튼을 눌러 form을 제출합니다.
* 입력된 정보들은 Post방식으로 DoRegister.java에 전달됩니다.
* 이때 회원가입은 중요한 정보가 포함되어 있기 때문에 보안을 위하여 Post 방식을 취했습니다. 
* 특히 성별은 radio 타입을 이용하며 선택하게 하였습니다.

![registrationform](https://user-images.githubusercontent.com/57996603/94365361-42af8800-010b-11eb-8337-4761eacf7d75.jpg)


***

### registerSuccess.jsp
* 회원가입이 성공적으로 잘 수행되면 본인이 가입 시 입력한 정보들을 확인하며 회원가입이 정상 처리됨을 알리는 페이지입니다.
* customer 속성의 값 정보들은 Expression language로 출력하여 보여줍니다.
* 확인 후 메인페이지로 돌아갈 수 있도록 하단에 go to home page 링크를 추가하였습니다.

![resuccess](https://user-images.githubusercontent.com/57996603/94365448-134d4b00-010c-11eb-8c90-b76d0bac0d38.jpg)

***





#회원가입을 성공한 후 LoginForm을 통해 정상적으로 Id와 Password 입력 시 로그인이 성공됨을 알 수 있습니다.
![login](https://user-images.githubusercontent.com/57996603/94365360-40e5c480-010b-11eb-9f86-7f890e9d0dc3.jpg)

 


