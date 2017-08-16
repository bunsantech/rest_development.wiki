### Spring Boot

We can use an starter for securing our API

Add dependencies
```
dependencies {
    ...
    compile("org.springframework.boot:spring-boot-starter-security")
    ...
}
```

That’s it, your entire app is protected via basic auth. The username is user and the password is a string randomly generated when you start the app.  If you start your Spring Boot app you will see the below message printed to the console (with a different password).

```
Using default security password: 9c19068a-46e0-4327-9891-279477e0d5bd
```

Example request:

```
curl -X "POST" "http://localhost:4010/greeting" \
     -H "Content-Type: application/json" \
     -u user:9c19068a-46e0-4327-9891-279477e0d5bd \
     -d $'{
  "name": "misael",
  "surname": "perez"
}'
```

### Play 2

For securing our API we will use the folloging annotation in each action in the controller

```
@Security.Authenticated
```

The @Security.Authenticated annotation adds a check to any Action that has the annotation. By default, it will call a method getUsername(Http.Context ctx) from the Security.Authenticator class which will attempt to retrieve token from header.

```java
public class ActionAuthenticator extends Security.Authenticator {  
    @Override
    public String getUsername(Http.Context ctx) {
        String token = getTokenFromHeader(ctx);
        if (token != null) {
            User user = User.find.where().eq("authToken", token).findUnique();
            if (user != null) {
                return user.username;
            }
        }
        return null;
    }

    @Override
    public Result onUnauthorized(Http.Context context) {
        return super.onUnauthorized(context);
    }

    private String getTokenFromHeader(Http.Context ctx) {
        String[] authTokenHeaderValues = ctx.request().headers().get("X-AUTH-TOKEN");
        if ((authTokenHeaderValues != null) && (authTokenHeaderValues.length == 1) && (authTokenHeaderValues[0] != null)) {
            return authTokenHeaderValues[0];
        }
        return null;
    }
}
```

And then we can use it in our controller as follows:

```java
@Security.Authenticated(ActionAuthenticator.class)
    public Result count() {
        ObjectNode result = Json.newObject();
        result.put("current_count", Integer.toString(counter.nextCount()));
        return ok(result);
    }
```

Example request:

```
curl "http://localhost:9000/count" \
     -H "X-AUTH-TOKEN: \"Test\""
```