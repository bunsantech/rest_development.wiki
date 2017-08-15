### Spring Boot

Using the annotation @RestController, we define controllers in our proyect. 

```java
@RestController
public class HelloController {
    @RequestMapping("/")
    public String index() {
        return "Greetings from Spring Boot!";
    }
}
```