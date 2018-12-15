Spring JDBC+ Spring MVC, WebForm, Security 를 활용하여 학점관리시스템을 만들었다.

 1. 학기별 이수 학점 조회-
테이블을 생성하여 학년,학기를 써준후 학점에는
DAO에서 sql문을 실행한후 controller에서 Model에 값넣어준후 view에서는 값을 가져온다. 
2. 수강 신청하기-
text 타입의 input 태그로 원하는 과목을 입력후 신청을 누르면 Contoller에서 Service를 불러오고 Service는 DAO를 이용해 sql문 실행.
subjects 테이블에 저장이 된다. 
3.수강 신청 조회-
sql문을 실행하여 subjects에 저장된 교과목들을 모두 불러온후
List에 저장한후 for문으로 값을 하나하나 써준다.
4.인증유무 체크-
security-context에 login과 logout을 추가
source에 url마다 접근할수있는 조건을 걸어준다.


