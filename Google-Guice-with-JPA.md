# Google Guice with JPA configuration
The following sections will get you started with the basic configuration of google-guice with JPA with a complete working example. The source code can be downloaded as well. This is intended for a beginner not for an advanced user.

***
### 1. Add dependencies

***

File : pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
	http://maven.apache.org/maven-v4_0_0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.prapps.tutorial</groupId>
	<artifactId>google-guice-jpa</artifactId>
	<packaging>jar</packaging>
	<version>1.0.0-SNAPSHOT</version>
	<name>google-guice</name>
	<url>http://maven.apache.org</url>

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
			<groupId>com.google.inject</groupId>
			<artifactId>guice</artifactId>
			<version>3.0</version>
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
			<groupId>com.google.inject.extensions</groupId>
			<artifactId>guice-persist</artifactId>
			<version>3.0</version>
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

	</dependencies>
</project>
```
### 2. Create the project structure 
![project structure](https://github.com/pratik006/tutorials/blob/master/google-guice-jpa/docs/project_structure.png)

### 3. Create the VO class

```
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
### 4. Create the Entity
```
package com.prapps.tutorial.guice.entities;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name="EMPLOYEE")
public class Employee {

	@Id
	@Column(name="ID")
	private long id;
	@Column(name="NAME")
	private String name;
	@Column(name="SALARY")
	private double salary;
	
	public Employee() {
		// TODO Auto-generated constructor stub
	}
	
	public Employee(long id, String name, double salary) {
		this.id = id;
		this.name = name;
		this.salary = salary;
	}
	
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
	@Override
	public String toString() {
		return "Employee [id=" + id + ", name=" + name + ", salary=" + salary + "]";
	}
	
}
```
### 5. Add the Service Interface

```
package com.prapps.tutorial.guice.service.api;

import java.util.Collection;

import com.prapps.tutorial.guice.vo.Employee;

public interface EmployeeService {

	void addEmployee(Employee employee);
	
	Collection<Employee> searchEmployeeByName(String name);
	
	Employee searchEmployeeById(Long id);
}
```

### 6. Add the DAO Interface
```
package com.prapps.tutorial.guice.dao.api;

import java.util.List;

import com.prapps.tutorial.guice.entities.Employee;

public interface EmployeeDao {

	void save(Employee employee);
	Employee findEmployeeById(long id);
	List<Employee> findEmployee(String name);
}
```
### 7. Service Implementation
```
package com.prapps.tutorial.guice.service.impl;

import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

import com.google.inject.Inject;
import com.google.inject.persist.Transactional;
import com.prapps.tutorial.guice.dao.api.EmployeeDao;
import com.prapps.tutorial.guice.service.api.EmployeeService;
import com.prapps.tutorial.guice.vo.Employee;

public class EmployeeServiceImpl implements EmployeeService {

	@Inject private EmployeeDao employeeDao;
	
	@Transactional
	public void addEmployee(Employee employee) {
		com.prapps.tutorial.guice.entities.Employee emp = new com.prapps.tutorial.guice.entities.Employee(
				employee.getId(),
				employee.getName(),
				employee.getSalary()
				);
		employeeDao.save(emp);
	}

	public Collection<Employee> searchEmployeeByName(String name) {
		Collection<Employee> result = new ArrayList<Employee>();
		List<com.prapps.tutorial.guice.entities.Employee> employees = employeeDao.findEmployee(name);
		for(com.prapps.tutorial.guice.entities.Employee emp : employees) {
			result.add(new Employee(emp.getId(), emp.getName(), emp.getSalary()));
		}
		return result;
	}

	public Employee searchEmployeeById(Long id) {
		com.prapps.tutorial.guice.entities.Employee employee = employeeDao.findEmployeeById(id);
		Employee empvo = new Employee();
		empvo.setId(employee.getId());
		empvo.setName(employee.getName());
		empvo.setSalary(employee.getSalary());
		return empvo;
	}

}
```
It is important to note that the method **addEmployee** is annotated with **com.google.inject.persist.Transactional**.
### 8. DAO Implementation
Note: When the DAO class is singleton the entityManager Provider should be used instead of directly injecting the entityManager by @inject EntityManager entityManager as in the later approach every invocation will be a new transaction. 
```
package com.prapps.tutorial.guice.dao.impl;

import java.util.List;

import javax.persistence.EntityManager;
import javax.persistence.criteria.CriteriaQuery;
import javax.persistence.criteria.Root;

import org.hibernate.Session;

import com.google.inject.Inject;
import com.google.inject.Provider;
import com.prapps.tutorial.guice.dao.api.EmployeeDao;
import com.prapps.tutorial.guice.entities.Employee;

public class EmployeeDaoImpl implements EmployeeDao {

	@Inject private Provider<EntityManager> emp;
	
	private Session getSession() {
		return emp.get().unwrap(Session.class);
	}
	
	public Employee findEmployeeById(long id) {
		return emp.get().find(Employee.class, id);
	}
	
	public List<Employee> findEmployee(String name) {
		/*Criteria criteria = getSession().createCriteria(Employee.class);
		criteria.add(Restrictions.eq("name", name));
		return (List<Employee>) criteria.list();*/
		CriteriaQuery<Employee> createQuery = emp.get().getCriteriaBuilder().createQuery(Employee.class);
		Root<Employee> root = createQuery.from(Employee.class);
		createQuery.where(root.get("name").in(name));
		return emp.get().createQuery(createQuery).getResultList();
	}
	
	public void save(Employee employee) {
		emp.get().merge(employee);
	}
}
```
### 9. persistence.xml
A simple database configuration with H2 database. Note the persistent-unit name should match while installing the JPAPersistModule in the next section.
```xml
<persistence xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd" version="2.0">
	<persistence-unit name="employee-persister" transaction-type="RESOURCE_LOCAL">
		<provider>org.hibernate.ejb.HibernatePersistence</provider>
		
		<class>com.prapps.tutorial.guice.entities.Employee</class>

		<properties>
			<property name="javax.persistence.jdbc.driver" value="org.h2.Driver" />
			<property name="javax.persistence.jdbc.url" value="jdbc:h2:mem:test" />
			<property name="javax.persistence.jdbc.user" value="sa" />
			<property name="javax.persistence.jdbc.password" value="" />
			<property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect" />
			<property name="hibernate.hbm2ddl.auto" value="create-drop" />
			<property name="show_sql" value="true" />
			<property name="hibernate.show_sql" value="true" />
			<property name="hibernate.temp.use_jdbc_metadata_defaults" value="false" />
		</properties>
	</persistence-unit>
</persistence>
```
### 10. Start the Persistence Service
This class starts the persistence service otherwise it will throw a Null
PointerException while accessing database. This can be further configured based on needs.
```
package com.prapps.tutorial.guice.ioc;

import com.google.inject.Inject;
import com.google.inject.Singleton;
import com.google.inject.persist.PersistService;

@Singleton
public class PersistenceInitializer {

	@Inject
	PersistenceInitializer(PersistService service) {
		service.start();
		// At this point JPA is started and ready.
	}
}
```

### 11. Guice configuration
```
package com.prapps.tutorial.guice.ioc;

import com.google.inject.AbstractModule;
import com.google.inject.Singleton;
import com.google.inject.matcher.Matchers;
import com.google.inject.persist.jpa.JpaPersistModule;
import com.prapps.tutorial.guice.aop.LogAspect;
import com.prapps.tutorial.guice.dao.api.EmployeeDao;
import com.prapps.tutorial.guice.dao.impl.EmployeeDaoImpl;
import com.prapps.tutorial.guice.service.api.EmployeeService;
import com.prapps.tutorial.guice.service.impl.EmployeeServiceImpl;

public class EmployeeAppInjector extends AbstractModule {

	@Override
	protected void configure() {
		// "employee-persister" is defined in the persistence.xml
		install(new JpaPersistModule("employee-persister"));
		bind(EmployeeService.class).to(EmployeeServiceImpl.class).in(Singleton.class);
		bind(EmployeeDao.class).to(EmployeeDaoImpl.class).in(Singleton.class);
		LogAspect logAspect = new LogAspect();
		requestInjection(logAspect);
		bindInterceptor(Matchers.subclassesOf(EmployeeService.class), Matchers.any(), logAspect);
		bind(PersistenceInitializer.class);
	}
}
```
For deploying in web environments 
      ```filter("/*").through(PersistFilter.class); ```
should be used and PersistenceInitializer is not required.

### 12. Test Client - Add the client to test the configuration
```
package com.prapps.tutorial.guice;

import java.util.Collection;

import org.apache.log4j.Logger;
import org.junit.Before;
import org.junit.Test;

import com.google.inject.Guice;
import com.google.inject.Injector;
import com.prapps.tutorial.guice.ioc.EmployeeAppInjector;
import com.prapps.tutorial.guice.ioc.PersistenceInitializer;
import com.prapps.tutorial.guice.service.api.EmployeeService;
import com.prapps.tutorial.guice.vo.Employee;

public class GuiceTestClient {

	private static final Logger LOG = Logger.getLogger(GuiceTestClient.class);
	private EmployeeService employeeService; 
	
	@Before public void setUp() {
		Injector injector = Guice.createInjector(new EmployeeAppInjector());
		//To start the jpa service add the following line        
		PersistenceInitializer ps = injector.getInstance(PersistenceInitializer.class);
		employeeService = injector.getInstance(EmployeeService.class);
	}
	
	@Test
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
	public void testSearchEmployee() {
		testAddEmployee();
		
		Employee employee = employeeService.searchEmployeeById(101l);
		assert("Souvik Majumder".equals(employee.getName()));
		assert(1234d == employee.getSalary());
	}
	
	@Test
	public void testSearchEmployeeByName() {
		testAddEmployee();
		
		Collection<Employee> employees = employeeService.searchEmployeeByName("Pratik Sengupta");
		assert(1 == employees.size());
		
		Employee employee = employees.iterator().next();
		assert("Pratik Sengupta".equals(employee.getName()));
		assert(4321d == employee.getSalary());
		LOG.debug(employee);
	}
}
```
### 13. Log4j.xml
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
   
    <logger name="org.hibernate" additivity="false">  
        <level value="trace" />
        <appender-ref ref="consoleAppender" />
    </logger> 
    
	<logger name="com.prapps.tutorial" additivity="false">  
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
### Conclusion
Point to keep in mind is to start the PersistenceService when using in local environment. For further info please visit [https://github.com/google/guice/wiki/JPA](https://github.com/google/guice/wiki/JPA) and to learn about transactional strategies refer to
[https://github.com/google/guice/wiki/Transactions](https://github.com/google/guice/wiki/Transactions)