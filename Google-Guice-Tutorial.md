Google Guice is an open source software framework which provides support for dependency injection using annotations to configure Java objects.

Following is an example for beginners.

***
### 1. Add dependencies

***

File : pom.xml


```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
	http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.prapps.tutorial</groupId>
  <artifactId>google-guice</artifactId>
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
	</dependencies>
</project>
```

### 2. Create the project structure
![project structure](https://github.com/pratik006/tutorials/blob/master/google-guice/docs/project_structure.png)

### 3. VO class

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
### 6. Logger class
```java
package com.prapps.tutorial.guice.aop;

import org.aopalliance.intercept.MethodInterceptor;
import org.aopalliance.intercept.MethodInvocation;
import org.apache.log4j.Logger;

public class LogAspect implements MethodInterceptor {
	
	private static final Logger LOG = Logger.getLogger(LogAspect.class);

	public Object invoke(MethodInvocation invocation) throws Throwable {
		LOG.trace(invocation.getMethod());
		if(null != invocation.getArguments() && invocation.getArguments().length > 0) {
			for(Object arg : invocation.getArguments()) {
				LOG.trace(arg.getClass() + " -- " + arg);
			}
		}
		Object response = invocation.proceed();
		LOG.trace(response);
		return response;
	}

	
}
```
### 7. Injector class
```java
package com.prapps.tutorial.guice.ioc;

import com.google.inject.AbstractModule;
import com.google.inject.Singleton;
import com.google.inject.matcher.Matchers;
import com.prapps.tutorial.guice.aop.LogAspect;
import com.prapps.tutorial.guice.service.api.EmployeeService;
import com.prapps.tutorial.guice.service.impl.EmployeeServiceImpl;

public class EmployeeAppInjector extends AbstractModule {

	@Override
	protected void configure() {
		bind(EmployeeService.class).to(EmployeeServiceImpl.class).in(Singleton.class);
		LogAspect logAspect = new LogAspect();
		requestInjection(logAspect);
		bindInterceptor(Matchers.subclassesOf(EmployeeService.class), Matchers.any(), logAspect);
	}
}
```
### 8. Tester class
```java
package com.prapps.tutorial.guice;

import java.util.Collection;

import org.junit.Before;
import org.junit.Test;

import com.google.inject.Guice;
import com.google.inject.Injector;
import com.prapps.tutorial.guice.ioc.EmployeeAppInjector;
import com.prapps.tutorial.guice.service.api.EmployeeService;
import com.prapps.tutorial.guice.vo.Employee;

public class Tester {

	private EmployeeService employeeService; 
	
	@Before public void setUp() {
		Injector injector = Guice.createInjector(new EmployeeAppInjector());        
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
	}
}
```
### 6. Log4j.xml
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

   <root>
      <level value="INFO"/>
      <appender-ref ref="consoleAppender"/>
      <appender-ref ref="fileAppender"/>
   </root>

</log4j:configuration>
```
