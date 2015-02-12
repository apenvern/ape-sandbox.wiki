Spring Boot Starter in a few steps.

#### Maven configuration

Minimale configuration for spring boot 

```xml
	<!-- Define spring-boot-starter-parent as parent is required for spring boot -->
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>1.1.10.RELEASE</version>
	</parent>

	<dependencies>
		<!-- Spring Boot dependency for web application  -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<!-- Maven plugin for launch Spring Boot -->
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
```

#### Spring Boot configuration

The class is responsible for the startup and basic configuration of Spring Boot. This is the first entry point for Spring.

**@EnableAutoConfiguration** tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings.

**@ComponentScan** Configures component scanning directives for use with @Configuration classes. Provides support parallel with Spring XML's <context:component-scan> element.

```java
@EnableAutoConfiguration
@ComponentScan(basePackages = {"com.github.ape.spring"})
public class AppConfig {
  public static void main(String[] args) {
    SpringApplication.run(AppConfig.class, args);
  }
}
```

#### Create the controller

Simple Hello world REST controller.

**@RestController** is the same as @Controller and @ResponseBody. All your method will have a {@code @ResponseBody}.

```java
@RestController
public class HelloController {

  @RequestMapping("/hello")
  public String index() {
    return "Hello World";
  }

}
```

#### Start Spring Boot

Run the following mvn command :
```shell
mvn spring-boot:run
```

Test the controller : [http://localhost:8080/hello](http://localhost:8080/hello)
