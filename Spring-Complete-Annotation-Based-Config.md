Bean wiring with 'Annotation Only' was a dream for many xml haters. Personally I feel both approach have certain advantages on their own. Here is an example of configuring spring without any xml configuration which also includes JPA configuration with annotations.

The code can be downloaded and the testcases can be executed as it is.

***
### 1. Add Maven Dependencies

***
File : pom.xml
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.prapps.tutorial</groupId>
	<artifactId>spring-java-config</artifactId>
	<version>0.0.1-SNAPSHOT</version>

	<properties>
		<spring.version>4.1.4.RELEASE</spring.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>log4j</groupId>
			<artifactId>log4j</artifactId>
			<version>1.2.17</version>
		</dependency>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.11</version>
		</dependency>
		<dependency>
			<groupId>org.hibernate.javax.persistence</groupId>
			<artifactId>hibernate-jpa-2.1-api</artifactId>
			<version>1.0.0.Final</version>
		</dependency>

		<dependency>
			<groupId>com.h2database</groupId>
			<artifactId>h2</artifactId>
			<version>1.4.185</version>
		</dependency>
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-core</artifactId>
			<version>4.3.8.Final</version>
		</dependency>
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-entitymanager</artifactId>
			<version>4.3.8.Final</version>
		</dependency>
		<dependency>
			<groupId>javax.inject</groupId>
			<artifactId>javax.inject</artifactId>
			<version>1</version>
		</dependency>

		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-core</artifactId>
			<version>${spring.version}</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>${spring.version}</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-test</artifactId>
			<version>${spring.version}</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-beans</artifactId>
			<version>${spring.version}</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-orm</artifactId>
			<version>${spring.version}</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-tx</artifactId>
			<version>${spring.version}</version>
		</dependency>

	</dependencies>
</project>
```
### 2. Create the project structure
![project structure](https://github.com/pratik006/tutorials/blob/master/spring/annotated-config/docs/spring-java-config.png)

### 3. Create a VO class

```java
package com.prapps.tutorial.guice.vo;

public class Employee {

	private long id;
	private String name;
	private double salary;
	
	public long getId() {
		return id;
	}
	public void setId(long id) {
		this.id = id;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public double getSalary() {
		return salary;
	}
	public void setSalary(double salary) {
		this.salary = salary;
	}
}
```
### 4. Service Interface

```java
package com.prapps.tutorial.guice.service.api;

import java.util.Collection;

import com.prapps.tutorial.guice.vo.Employee;

public interface EmployeeService {

	void addEmployee(Employee employee);
	
	Collection<Employee> searchEmployeeByName(String name);
	
	Employee searchEmployeeById(Long id);
}
```
### 5. ServiceImpl class

```java
package com.prapps.tutorial.guice.service.impl;

import java.util.ArrayList;
import java.util.Collection;
import java.util.HashMap;
import java.util.Map;
import java.util.Map.Entry;

import com.prapps.tutorial.guice.service.api.EmployeeService;
import com.prapps.tutorial.guice.vo.Employee;

public class EmployeeServiceImpl implements EmployeeService {

	private Map<Long, Employee> employeeMap = new HashMap<Long, Employee>();
	
	public void addEmployee(Employee employee) {
		employeeMap.put(employee.getId(), employee);
	}

	public Collection<Employee> searchEmployeeByName(String name) {
		Collection<Employee> result = new ArrayList<Employee>();
		for(Entry<Long, Employee> entry : employeeMap.entrySet()) {
			if(entry.getValue().getName().equals(name)) {
				result.add(entry.getValue());
			}
		}
		return result;
	}

	public Employee searchEmployeeById(Long id) {
		return employeeMap.get(id);
	}

}
```
### 6. Dao Interface
```java
package com.prapps.tutorial.spring.dao.api;

import java.util.List;

import com.prapps.tutorial.spring.entities.Employee;

public interface EmployeeDao {

	void save(Employee employee);
	Employee findEmployeeById(long id);
	List<Employee> findEmployee(String name);
}
```
### 7. DaoImpl class
```java
package com.prapps.tutorial.spring.dao.impl;

import java.util.List;

import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import javax.persistence.criteria.CriteriaQuery;
import javax.persistence.criteria.Root;

import com.prapps.tutorial.spring.dao.api.EmployeeDao;
import com.prapps.tutorial.spring.entities.Employee;

public class EmployeeDaoImpl implements EmployeeDao {

	//@Inject -- should not use @Inject
	@PersistenceContext private EntityManager emp;
	
	public Employee findEmployeeById(long id) {
		return emp.find(Employee.class, id);
	}
	
	public List<Employee> findEmployee(String name) {
		CriteriaQuery<Employee> createQuery = emp.getCriteriaBuilder().createQuery(Employee.class);
		Root<Employee> root = createQuery.from(Employee.class);
		createQuery.where(root.get("name").in(name));
		return emp.createQuery(createQuery).getResultList();
	}
	
	public void save(Employee employee) {System.err.println(emp);
		emp.merge(employee);
	}
}

```
### 8. Configuring the ApplicationContext
```java
package com.prapps.tutorial.spring.ioc;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

import com.prapps.tutorial.spring.dao.api.EmployeeDao;
import com.prapps.tutorial.spring.dao.impl.EmployeeDaoImpl;
import com.prapps.tutorial.spring.service.api.EmployeeService;
import com.prapps.tutorial.spring.service.impl.EmployeeServiceImpl;

@Configuration
@ComponentScan("com.prapps.tutorial")
public class AppContext {

	@Bean
	public EmployeeService employeeService() {
		EmployeeService employeeService = new EmployeeServiceImpl();
		return employeeService;
	}

	@Bean
	public EmployeeDao employeeDao() {
		EmployeeDao employeeDao = new EmployeeDaoImpl();

		return employeeDao;
	}

}

```
### 9. JPA Persistence Configuration
```java
package com.prapps.tutorial.spring.ioc;

import java.util.Properties;

import javax.inject.Singleton;
import javax.persistence.EntityManager;
import javax.persistence.EntityManagerFactory;
import javax.sql.DataSource;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.DependsOn;
import org.springframework.context.annotation.Scope;
import org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.orm.jpa.JpaTransactionManager;
import org.springframework.orm.jpa.JpaVendorAdapter;
import org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean;
import org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.annotation.EnableTransactionManagement;

@Configuration
@EnableTransactionManagement
@Singleton
public class PersistenceConfig {

	private static final String PERSISTENT_UNIT_NAME = "employee-persister";
	
	@Bean
	@Scope("singleton")
	protected EntityManager entityManager(EntityManagerFactory entityManagerFactory) {
		System.err.println(entityManagerFactory.createEntityManager());
		return entityManagerFactory.createEntityManager();
	}
	
	@Bean(name=PERSISTENT_UNIT_NAME)
	@Scope("singleton")
	@DependsOn("dataSource")
	protected LocalContainerEntityManagerFactoryBean entityManagerFactory() {
		Properties entityManagerProperties = new Properties();
		entityManagerProperties.put("hibernate.dialect", "org.hibernate.dialect.H2Dialect");
		entityManagerProperties.put("hibernate.hbm2ddl.auto", "create-drop");
		entityManagerProperties.put("show_sql", "true");
		entityManagerProperties.put("hibernate.show_sql", "true");
		entityManagerProperties.put("hibernate.temp.use_jdbc_metadata_defaults", "false");
		
		LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
		em.setDataSource(dataSource());
		em.setPackagesToScan(new String[] { "com.prapps.tutorial.spring.entities" });

		JpaVendorAdapter vendorAdapter = new HibernateJpaVendorAdapter();
		em.setJpaVendorAdapter(vendorAdapter);
		em.setJpaProperties(entityManagerProperties);
		return em;
	}

	@Bean
	protected DataSource dataSource() {
		DriverManagerDataSource dataSource = new DriverManagerDataSource();
		dataSource.setDriverClassName("org.h2.Driver");
		dataSource.setUrl("jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=true;");
		dataSource.setUsername("sa");
		dataSource.setPassword("");
		return dataSource;
	}

	@Bean
	protected PlatformTransactionManager transactionManager(EntityManagerFactory emf) {
		JpaTransactionManager transactionManager = new JpaTransactionManager();
		transactionManager.setEntityManagerFactory(emf);

		return transactionManager;
	}

	@Bean
	protected PersistenceExceptionTranslationPostProcessor exceptionTranslation() {
		return new PersistenceExceptionTranslationPostProcessor();
	}
}
```

It must be kept in mind that ```java@Inject``` should not be used when injecting the ```javaEntityManager``` as it will create a new instance of entityManager every time. You can avoid this by requesting a transactional EntityManager (also called "shared ```EntityManager```" because it is a shared, thread-safe proxy for the actual transactional EntityManager) to be injected instead of the factory:

The ```java@PersistenceContext``` annotation has an optional attribute type, which defaults to ```javaPersistenceContextType.TRANSACTION```. This default is what you need to receive a shared ```javaEntityManager``` proxy. The alternative, ```javaPersistenceContextType.EXTENDED```, is a completely different affair: This results in a so-called extended EntityManager, which is not thread-safe and hence must not be used in a concurrently accessed component such as a Spring-managed singleton bean. Extended EntityManagers are only supposed to be used in stateful components that, for example, reside in a session, with the lifecycle of the ```javaEntityManager``` not tied to a current transaction but rather being completely up to the application.
Please refer to [Spring Docs](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/orm.html) for further details.

The ```java@EnableTransactionManagement``` anotation enables Spring's annotation-driven transaction management capability, similar to the support found in Spring's &lt;tx:*&gt; XML namespace. Please refer to [Spring API](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/transaction/annotation/EnableTransactionManagement.html) for further details.

For reference, the example above can be compared to the following Spring XML configuration:
```xml
 <beans>
     ...
     <tx:annotation-driven/>

     <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"/>
     <bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
         <constructor-arg ref="dataSource"/>
     </bean>
 </beans>
```

### 10. TestClient
```java
package com.prapps.tutorial.spring.java.config;

import java.util.Collection;

import javax.inject.Inject;
import javax.transaction.Transactional;

import org.apache.log4j.Logger;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

import com.prapps.tutorial.spring.ioc.AppContext;
import com.prapps.tutorial.spring.service.api.EmployeeService;
import com.prapps.tutorial.spring.vo.Employee;

@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes={AppContext.class})
public class SpringJavaConfigTestClient {

	private static final Logger LOG = Logger.getLogger(SpringJavaConfigTestClient.class);
	@Inject private EmployeeService employeeService; 
	
	@Test
	@Transactional
	public void testAddEmployee() {
		Employee employee = new Employee();
		employee.setId(101l);
		employee.setName("Souvik Majumder");
		employee.setSalary(1234.0d);
		employeeService.addEmployee(employee);
		
		employee = new Employee();
		employee.setId(102l);
		employee.setName("Pratik Sengupta");
		employee.setSalary(4321.0d);
		employeeService.addEmployee(employee);
		
		employee = new Employee();
		employee.setId(103l);
		employee.setName("Debojit Chatterjee");
		employee.setSalary(8675.0d);
		employeeService.addEmployee(employee);
	}
	
	@Test
	@Transactional
	public void testSearchEmployee() {
		testAddEmployee();
		
		Employee employee = employeeService.searchEmployeeById(101l);
		assert("Souvik Majumder".equals(employee.getName()));
		assert(1234d == employee.getSalary());
	}
	
	@Test
	@Transactional
	public void testSearchEmployeeByName() {
		testAddEmployee();
		
		Collection<Employee> employees = employeeService.searchEmployeeByName("Pratik Sengupta");
		assert(employees.size() > 0);
		
		Employee employee = employees.iterator().next();
		assert("Pratik Sengupta".equals(employee.getName()));
		assert(4321d == employee.getSalary());
		LOG.debug(employee);
	}
}
```
### 11. Log4j.xml
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
<log4j:configuration debug="true"
                     xmlns:log4j='http://jakarta.apache.org/log4j/'>

   <appender name="consoleAppender" class="org.apache.log4j.ConsoleAppender">
      <layout class="org.apache.log4j.PatternLayout">
         <param name="ConversionPattern" value="%d{dd MMM yyyy HH:mm:ss} %5p %c{1} - %m%n"/>
      </layout>
   </appender>

   <appender name="fileAppender" class="org.apache.log4j.RollingFileAppender">
      <param name="append" value="false"/>
      <param name="file" value="out/learning.log"/>
      <layout class="org.apache.log4j.PatternLayout">
         <param name="ConversionPattern" value="%d{ABSOLUTE} %-5p [%c{1}] %m%n"/>
      </layout>
   </appender>
   
    <logger name="com.prapps.tutorial" additivity="false">  
        <level value="trace" />
        <appender-ref ref="consoleAppender" />
    </logger> 
    
     <logger name="org.hibernate" additivity="false">  
        <level value="trace" />
        <appender-ref ref="consoleAppender" />
    </logger> 

   <root>
      <level value="INFO"/>
      <appender-ref ref="consoleAppender"/>
      <appender-ref ref="fileAppender"/>
   </root>

</log4j:configuration>
```

One of the major advantage of configuring the EntityManager with annotation is that we can use package scanner otherwise using persistence.xml we had to list all the entity classes or give the jar location.