# Google Guice with JPA configuration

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
### 4. Service Interface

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

### 5. DAO Interface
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
### 6. DAO Implementation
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