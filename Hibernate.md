자바 언어를 위한 객체 관계 매핑 프레임워크이다. 객체 지향 도메인 모델을 관계형 데이터베이스로 매핑하기 위한 프레임워크를 제공한다.

## pom.xml
```
      <dependency>
          <groupId>org.springframework</groupId>
          <artifactId>spring-orm</artifactId>
          <version>${org.springframework-version}</version>
      </dependency>

      <dependency>
          <groupId>org.hibernate</groupId>
          <artifactId>hibernate-core</artifactId>
          <version>5.2.12.Final</version>
      </dependency>
```
## dao-context.xml

Annotation 기능 활성화 <p>
```
        <context:annotation-config></context:annotation-config>
```
1. dataSource을 Bean으로 등록
```
	<bean id="dataSource"
		class="org.apache.commons.dbcp2.BasicDataSource"
		destroy-method="close">
		<property name="driverClassName"
			value="${jdbc.driverClassName}" />
		<property name="url" value="${jdbc.url}" />
		<property name="username" value="${jdbc.username}" />
		<property name="password" value="${jdbc.password}" />
	</bean>
```
2. SessionFactory을 Bean으로 등록 <p>
```
	<bean id="sessionFactory"
		class="org.springframework.orm.hibernate5.LocalSessionFactoryBean">
		<property name="dataSource" ref="dataSource"></property>
		<property name="packagesToScan">
			<list>
				<value>kr.ac.hansung.cse.model</value>
			</list>
		</property>

		<property name="hibernateProperties">
			<props>
				<prop key="hibernate.dialect">org.hibernate.dialect.MySQL5Dialect</prop>
				<prop key="hibernate.hbm2ddl.auto">create</prop>
				<prop key="hibernate.show_sql">true</prop>
				<prop key="hibernate.format_sql">false</prop>
			</props>
		</property>
	</bean>
```
3. Transaction Manager을 Bean으로 등록 <p>
```
	<tx:annotation-driven transaction-manager="transactionManager" />
	<!-- namespace에서 tx 체크해야 한다. -->
	<bean id="transactionManager"
		class="org.springframework.orm.hibernate5.HibernateTransactionManager">
		<property name="sessionFactory" ref="sessionFactory"></property>
	</bean>
 ```



## Product.java
```
@Entity
@Table(name="product")
public class Product {
	@Id // primary key로 지정
	@GeneratedValue(strategy=GenerationType.AUTO) // 자동으로 값 지정해준다.
	private int id;
```
AUTO : Hibernate에서 알아서 선택해주는데 MySQL에서는 TABLE이 된다. <p>
TABLE : Sequence Number를 저장해주는 Sequence Table을 만들어 값을 준다. -> Performance에 좋지 않다. <p>
IDENTITY : Sequence Table을 만들지 않고 Auto Increment column을 이용하여 값을 지정해 준다. <p>


## ProductDao.java
```

```
