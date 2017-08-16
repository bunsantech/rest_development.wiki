### Spring boot

###### Root Folders

```
├── build.gradle
├── gradlew
├── gradlew.bat
├── pom.xml
└── src
    ├── main
    └── test
```

###### Source Directories

```
├── main
│   ├── java
│   │   └── hello
│   │       ├── Application.java
│   │       ├── Greeting.java
│   │       ├── GreetingController.java
│   │       ├── HelloController.java
│   │       └── Person.java
│   └── resources
│       └── application.properties
└── test
    └── java
        └── hello
            ├── HelloControllerIT.java
            └── HelloControllerTest.java
```

Application class contains @SpringBootApplication annotation that adds all of the following:

@Configuration tags the class as a source of bean definitions for the application context.
@EnableAutoConfiguration tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings.
Normally you would add @EnableWebMvc for a Spring MVC app, but Spring Boot adds it automatically when it sees spring-webmvc on the classpath. This flags the application as a web application and activates key behaviors such as setting up a DispatcherServlet.
@ComponentScan tells Spring to look for other components, configurations, and services in the hello package, allowing it to find the controllers.

The main() method uses Spring Boot’s SpringApplication.run() method to launch an application.

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @Bean
    public CommandLineRunner commandLineRunner(ApplicationContext ctx) {
        return args -> {

            System.out.println("Let's inspect the beans provided by Spring Boot:");

            String[] beanNames = ctx.getBeanDefinitionNames();
            Arrays.sort(beanNames);
            for (String beanName : beanNames) {
                System.out.println(beanName);
            }
        };
    }
}
```

### Play 2

###### Root Folders

```
├── LICENSE
├── README.md
├── app
├── build.sbt
├── conf
├── logs
├── project
├── public
├── sbt
├── sbt-dist
├── sbt.bat
├── target
└── test
```

###### Application Directory

```
├── Module.java
├── controllers
├── filters
├── services
└── views
```

The app directory contains all executable artifacts: Java and Scala source code, templates and compiled assets’ sources.

There are three packages in the app directory, one for each component of the MVC architectural pattern.