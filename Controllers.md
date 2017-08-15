# Controllers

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

And then it's ready for use by Spring MVC to handle web requests. When invoked from a browser or using curl on the command line, the method returns pure text. That’s because @RestController combines @Controller and @ResponseBody, two annotations that results in web requests returning data rather than a view.

Adding this new controller will return response as JSON.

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

Response:

```json
{
  "id": 1,
  "content": "Hello, misael!"
}
```

### Play 2

We create a controler class extenidng from *Controller* class

```java
public class HomeController extends Controller {
    public Result index() {
        return ok(index.render("Your new application is ready."));
    }
}
```

The configuration in the *routes* file means that this method will be called when the application receives a *GET* request with a path of */*

Adding this new controller will return response as JSON.

```java
public class CountController extends Controller {

    private final Counter counter;

    @Inject
    public CountController(Counter counter) {
       this.counter = counter;
    }
    
    public Result count() {
        ObjectNode result = Json.newObject();
        result.put("current_count", Integer.toString(counter.nextCount()));
        return ok(result);
    }
}
```

Response:

```json
{"current_count":"2"}
```