Welcome to the HomeWork2 wiki!
pom.xml에 dbcp2와 jdvc, mysql, hibernate 등을 maven repository에서 소스를 얻어 포함시켰고
ApplyController와 CourseController, HomeController를 이용해 MVC의 C를 의미하는 컨트롤러를 구축한다.
HomeController에는 get method를 이용해 home.jsp를 출력하도록 한다.
CourseController는 Courseservice와 연계하였고 수강했던 내역을 조회할 때 학기를 입력하면 해당 학기를 출력하도록 매핑한다.
ApplyController는 다음 학기 수강 신청을 할 때 사용하는 것으로, 신청할 예상 교과목을 받는 것으로 연계된다.