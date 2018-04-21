# Apache Tiles #
* Free open-sourced templating framework for modern Java applications

* For complex web sites it remains the easiest and most elegant way to work alongside any MVC technology

* Tiles allows authors to define page fragments which can be assembled into a complete pages at runtime

* The templates streamline the development of a consistent look and feel across an entire application

## pom.xml

		<dependency>
			<groupId>org.apache.tiles</groupId>
			<artifactId>tiles-extras</artifactId>
			<version>3.0.8</version>
		</dependency>

## Tile attribute
Header,  Menu, Footer,  Body
- 보통 header, menu, footer는 동일하고 body만 바뀜
- extends attribute를 사용해서 상속 가능

## tile.xml

<tiles-definitions>

	<definition name="base" template="(적용될 jsp파일 경로)">
		<put-attribute name="title" value="eStore homepage" />
		<put-attribute name="menu" value="/WEB-INF/templates/menu.jsp" />
		<put-attribute name="footer" value=""footer로 적용할 jsp파일 경로" />
	</definition>

	<definition name="home" extends="(상속받을 tile definition name)"> // 덮어쓰기 , 추가가 가능하다.
		<put-attribute name="title" value="My eStore homepage" />
		<put-attribute name="body" value="/WEB-INF/views/home.jsp" />
	</definition>

</tiles-definitions>


## Programming Tiles Page
- tiles는 springMVC와 통합될 수 있다.
- Maven을 이용한다면 의존성 추가
- 객체는 spring이 만드므로 Controller에 설정만 해 놓으면 설정, 제어 모두 spring에처 처리해준다.

## servlet-context.xml
	<beans:bean
		class="org.springframework.web.servlet.view.tiles3.TilesViewResolver"
		id="tilesViewResolver">
	</beans:bean>
        // beans설정 안해도 된다. 
        // tileViewResolves : logical view name을 tiles definition으로 바꿔준다.

	<beans:bean id="tilesConfigurer"
		class="org.springframework.web.servlet.view.tiles3.TilesConfigurer">
		<beans:property name="definitions">
			<beans:list>
				<beans:value>(tiles.xml의 경로)</beans:value>
			</beans:list>
		</beans:property>
	</beans:bean>
        // tilesConfiguerer : 정의가 되어 있는 파일 집합(tiles.xml)을 사용하여 tilesContainer를 구성

## layout.jsp
	<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%> // core 태그 사용
	<%@ taglib uri="http://tiles.apache.org/tags-tiles" prefix="tiles"%> tiles 태그 사용

	// core 태그 - css파일
	<link href="<c:url value="/resources/css/bootstrap.min.css"/>"
		rel="stylesheet">
	</link>

	// tiles 태그
	<title><tiles:insertAttribute name="title" /></title>
	<body>
		<div>
			<tiles:insertAttribute name="menu" /> 
			<tiles:insertAttribute name="body" />
			<tiles:insertAttribute name="footer" />
		</div>
	</body>