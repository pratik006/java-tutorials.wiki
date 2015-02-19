Here is how we can configure a spring based Java Web Project without any xml configurations (even skipping the web.xml !). This is made pretty easy by the ```
org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer
``` class of spring-webmvc.

The code can be downloaded and the testcases can be executed as it is.

***
### 1. Add Maven Dependencies

***
File : pom.xml
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.prapps.tutorial</groupId>
	<artifactId>spring-java-webconfig</artifactId>
	<version>0.0.1-SNAPSHOT</version>

	<properties>
		<spring.version>4.1.4.RELEASE</spring.version>
	</properties>

	<dependencies>
		<dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>3.1.0</version>
            <scope>provided</scope>
        </dependency>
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
			<artifactId>spring-beans</artifactId>
			<version>${spring.version}</version>
		</dependency>
		<dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
        </dependency>

	</dependencies>
	<packaging>war</packaging>
</project>
```
***
Folder Structure

![Folder Structure](https://github.com/pratik006/tutorials/blob/master/spring/annotated-web-config/docs/folder_structure.png?raw=true)

***
###2. Configure the WebApplication via Java instead of web.xml or spring-config.xml.

```java
package com.prapps.tutorial.spring.web.ioc;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer;

public class WebAppConfigurer extends AbstractAnnotationConfigDispatcherServletInitializer {

	@Override
    protected Class<?>[] getRootConfigClasses() {
        return new Class<?>[0];
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class<?>[]{ WebAppConfig.class };
    }

    @Override
    protected String[] getServletMappings() {
        return new String[]{ "/" };
    }

    @Configuration
    @EnableWebMvc
    @ComponentScan("com.prapps.tutorial.spring.web.ioc")
    public static class WebAppConfig {
    	
    }
}
```
***
###3. Configure the Spring Controller
```java
package com.prapps.tutorial.spring.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class IndexController {

	@RequestMapping(value="/")
    public String index() {
        return "index";
    }
}
```

***
###4. Create an index page to test the application.
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Index</title>
</head>
<body>
Welcome !
</body>
</html>
```
***
###5. Done !!!
Deploy the application on server and type the following url
http://localhost:8080/spring-java-webconfig/
![Screenshot](https://github.com/pratik006/tutorials/blob/master/spring/annotated-web-config/docs/Screenshot.png?raw=true)

***
Conclusion
So we find that we can configure Spring based Web Application even without a web.xml or any xml configuration file and that too as easy as any other HelloWorld program. Spring also allows configuring JPA EntityMangagerFactory without a persistence.xml which is covered [here.](https://github.com/pratik006/tutorials/wiki/Spring-Complete-Annotation-Based-Config)