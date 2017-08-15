### Spring Boot

End point definitions are made trought Rest Controllers.

We can define a new rest controller using the @RestController annotation 

```java
@RestController
public class HelloController {
    @RequestMapping("/")
    public String index() {
        return "Greetings from Spring Boot!";
    }
}
```

Inside the controller with the annotation @RequestMapping we define the URL of the WS.

````
http://locahost:8080/
````


We can agreagate more controllers creating new classes and adding the  @RestController annotation

```java
@RestController
public class GreetingController {

    private static final String template = "Hello, %s!";
    private final AtomicLong counter = new AtomicLong();
    
    @RequestMapping(value = "/greeting", method = RequestMethod.POST)
    public Greeting greeting(@RequestBody Person person) {
      return new Greeting(counter.incrementAndGet(),
                          String.format(template, person.getName()));
    }
}
```