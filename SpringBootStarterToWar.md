Configuration for change Spring Boot App to war application.

Spring Boot Reference Guide : http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#howto-create-a-deployable-war-file

We start from Spring Boot Starter [[SpringBootStarter]].

#### Spring configuration 

The AppConfig became : 

```java
/**
 * The class is responsible for the startup and basic configuration of Spring Boot. This is the
 * first entry point for Spring. <br>
 * {@link EnableAutoConfiguration @EnableAutoConfiguration} tells Spring Boot to start adding beans
 * based on classpath settings, other beans, and various property settings. <br>
 * {@link ComponentScan @ComponentScan} Configures component scanning directives for use with @Configuration
 * classes. Provides support parallel with Spring XML's <context:component-scan> element.
 * 
 * @author apenvern
 */
@SpringBootApplication
@ComponentScan(basePackages = {"com.github.ape.spring"})
public class AppConfig extends SpringBootServletInitializer {

  @Override
  protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
    return application.sources(AppConfig.class);
  }

  public static void main(String[] args) throws Exception {
    SpringApplication.run(AppConfig.class, args);
  }

}
```

#### Maven configuration

```xml
  <!-- Change the type of maven projet to war -->
  <packaging>war</packaging>

  <!-- Exclude Tomcat Embeded dependecy -->
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>
  </dependency>

  <!-- Jetty configuration : mvn jetty:run -->
  <!-- Test url : http://localhost:8080/jetty/hello -->
  <plugin>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-maven-plugin</artifactId>
    <version>9.2.9.v20150224</version>
    <configuration>
      <scanIntervalSeconds>10</scanIntervalSeconds>
      <webApp>
        <contextPath>/jetty</contextPath>
      </webApp>
    </configuration>
  </plugin>

  <!-- Cargo configuration for Tomcat : mvn cargo:run -->
  <!-- Test url : http://localhost:8080/tomcat/hello -->
  <plugin>
    <groupId>org.codehaus.cargo</groupId>
    <artifactId>cargo-maven2-plugin</artifactId>
    <version>1.4.14</version>
    <configuration>
      <container>
        <containerId>tomcat8x</containerId>
        <log>${project.build.directory}/cargo/logs/cargo.log</log>
        <output>${project.build.directory}/cargo/logs/container.log</output>
      </container>
      <deployables>
        <deployable>
          <groupId>${project.groupId}</groupId>
          <artifactId>${project.artifactId}</artifactId>
          <type>war</type>
          <properties>
            <context>/tomcat</context>
          </properties>
        </deployable>
      </deployables>
    </configuration>
  </plugin>

```

#### Start Spring Boot App

For Jetty run the following mvn command :
```shell
mvn jetty:run
```
Test the controller : [http://localhost:8080/jetty/hello](http://localhost:8080/jetty/hello)

For Tomcat run the following mvn command :
```shell
mvn cargo:run
```
Test the controller : [http://localhost:8080/tomcat/hello](http://localhost:8080/tomcat/hello)