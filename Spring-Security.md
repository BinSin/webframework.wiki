## pom.xml

1. spring-security-core
2. spring-security-config
3. spring-security-web

		<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-core</artifactId>
			<version>${spring-security-version}</version>
		</dependency>

		<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-config</artifactId>
			<version>${spring-security-version}</version>
		</dependency>

		<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-web</artifactId>
			<version>${spring-security-version}</version>
		</dependency>


## appServlet

security-context 추가

## web.xml

param-value에 
/WEB-INF/spring/appServlet/security-context.xml 추가

## security-context.xml

1. namespaces에 security 체크

2. sec 에 있는 beans 에 추가
   * authentication-manager -> authentication-provider -> jdbc-user-service 
     - jdbc-user-service에서 reference 값으로는 dao-context의 bean id를 입력
     - authorities, users의 query 입력

   *  http -> intercept-url -> form-login
     - intercept-url 에 access 되는 Role 설정 : hasRole("ROLE_ADMIN"), pattern 설정 : /admin/**
     - form-login 에 intercept되어 보내질 url 설정


## Login
1. /login, GET -> /login, POST
2. 에러 시 : /login?error
3. 로그아웃 시 : /logout, POST -> /logout?logout, GET
-> POST 부분은 Spring이 알아서 처리해준다

* CSRF 공격 : 토큰을 이용하여 이를 방지한다.

* 로그인 하면 세션ID를 쿠키에 저장