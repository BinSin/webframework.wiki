## MVC모델이란? 

Model-View-Controller의 약자로 어플리케이션을 세가지의 역할로 구분한 개발 방법론이다. 이 아키텍처 패턴을 효과적으로 사용하면 사용자 인터페이스로부터 비즈니스 로직을 분리하여 어플리케이션의 시각적 요소와 그 이면에서 실행되는 비즈니스 로직을 서로 영향 없이 수정 및 유지보수할 수 있다는 장점이 있다.

### Model 영역
애플리케이션에 비즈니스 로직과 사용되는 데이터를 다루는 영역이다.
일반적으로 비즈니스 데이터는 DBMS에 의해 관리되고, 그 데이터를 다루는 연산은 SQL문을 통해 구현된다.

### View 영역
최종 사용자에게 보여줄 프리젠테이션 로직을 담당하는 영역이다.
일반적으로 자바 웹 애플리케이션에서는 JSP를 통해 구현된다.

### Controller 영역
사용자의 요청을 받아 이를 수행하기 위한 비즈니스 로직을 선택하고 호출하며,
수행한 비즈니스 로직의 결과를 뷰를 통해 보여준다.
=> 사용자가 Controller에게 요청을 보내면 Controller는 Model을 통해서 데이터를 가져오고 그 정보를 바탕으로 시각적인 표현을 담당하는 View를 제어해서 사용자에게 전달하게 된다.

출처: http://tenlie10.tistory.com/2 [게임 개발자 블로그]



## Inversion of Control (제어의 역전)
모든 작업을 사용자가 아닌 famework가 제어한다.

### IoC 구현방법
DL (Dependency Lookup)  - 의존성 검색
저장소에 저장되어 있는 빈(Bean)에 접근하기 위해서 개발자들이 컨테이너에서 제공하는 API를 이용하여 빈(Bean)을 Lookup 하는 것

DI(Dependency Injection) - 의존성 주입
DL을 사용시에는 컨테이너에 대한 종속성이 증가하기 때문에, 이러한 종속성을 줄이기 위해서 DI를 사용
각 계층 사이, 각 객체(클래스)사이에 필요로 하는 의존 관계를 컨테이너가 자동으로 연결 해주는 것
각 클래스 사이의 의존 관계를 빈 설정(Bean Definition) 정보를 바탕으로 컨테이너가 자동으로 연결해주는 것

출처: http://homesi.tistory.com/entry/IoCInversion-of-Control-제어의-역전 [세상의 이치로 바라본다]


## 중요
1. pom.xml 에 의존성 추가
2. web.xml 에 context 파일의 위치 표시
3. 한글깨짐 방지는 web.xml에서 방지 설정 해줘야 한다.

## WEB-INF
1. DB 사용은 WEB-INF 내게 jdbc 연결을 위한 파일 저장
2. tile 사용은 servlet-context.xml파일에 설정 뒤 template 파일들을 만들 뒤 tile에 위치 넣음
3. view 폴더 내에 페이지 jsp파일 저장

## Java
1. model 에 lombok을 사용하여 객체 생성
2. controller : url 맵핑하여 객체 전해주고 처리된 정보를 다시 보내줌)
   -> service : controller에서 요구된 서비스를 처리
   -> dao : db 처리를 담당
