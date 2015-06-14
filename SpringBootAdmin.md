# Sample for spring boot admin 

Spring boot admin is an interface for access to admin services of Spring boot application.
For more information [Official Site](https://blog.codecentric.de/en/2014/08/spring-boot-admin-2/) , [Github](https://github.com/codecentric/spring-boot-admin).

We have 2 project : 
* spring-boot-admin : the project that will be the server part
* spring-boot-actuator-starter : the project will be the client part. The application where you get the spring metric.

## Configuration of spring-boot-admin

### Maven configuration

The following dependencies should be add : 

```xml
		<!-- Spring boot admin -->
		<dependency>
			<groupId>de.codecentric</groupId>
			<artifactId>spring-boot-admin-server</artifactId>
			<version>1.2.1</version>
		</dependency>
		<dependency>
			<groupId>de.codecentric</groupId>
			<artifactId>spring-boot-admin-server-ui</artifactId>
			<version>1.2.1</version>
		</dependency>
```

#### Start Spring Boot Admin

Run the following mvn command :
```shell
mvn clean verify cargo:run
```
Test the controller : [http://localhost:8081/spring-boot-admin/](http://localhost:8081/spring-boot-admin/)

## Configuration of spring-boot-actuator-starter

### Maven configuration

The following dependency should be add : 

```xml
		<!-- Spring Boot Admin Client with Spring Boot Actuator -->
		<dependency>
			<groupId>de.codecentric</groupId>
			<artifactId>spring-boot-admin-starter-client</artifactId>
			<version>1.2.1</version>
		</dependency>
```

For add the time of the build we add the following properties :
```xml
	<properties>
	    <timestamp>${maven.build.timestamp}</timestamp>
	    <maven.build.timestamp.format>yyyy-MM-dd HH:mm</maven.build.timestamp.format>
	</properties>
```

### Application configuration

In your application configuration file add the following configuration : 

```yaml
# Fichier de configuration du build maven de l application Antenne WS
# Ce fichier est au format Yaml attention il ne faut pas remplacer les espaces par des tabulations.

# Information sur l'application
info:
  artifact: @project.artifactId@
  name: @project.name@
  description: @project.description@
  version: @project.version@
  date: @timestamp@

# Configuration de Spring Actuator
spring.boot.admin:
  url: http://localhost:8081/spring-boot-admin
  client.serviceUrl: http://localhost:8080/tomcat/
```