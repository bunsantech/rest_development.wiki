### Spring Boot

We can use a spring library to add oAuth2 authentication 

```
org.springframework.security.oauth:spring-security-oauth2
```

In our application we have to add the @EnableResourceServer annotation to indicate that all paths will be secured with oAuth2, except for the authentications paths.

```java
@SpringBootApplication
@EnableResourceServer
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

###### Authorize Paths

```
/oauth/authorize
```


Then we have to configure the OAuth2 module

```java
@Configuration
@EnableAuthorizationServer

public class OAuth2Config extends AuthorizationServerConfigurerAdapter {

	@Autowired
	@Qualifier("userDetailsService")
	private UserDetailsService userDetailsService;

	@Autowired
	private AuthenticationManager authenticationManager;

	@Value("${gigy.oauth.tokenTimeout:3600}")
	private int expiration;

	@Bean
	public PasswordEncoder passwordEncoder() {
	 return new BCryptPasswordEncoder();
	}

	@Override
	public void configure(AuthorizationServerEndpointsConfigurer configurer) throws Exception {
	 	configurer.authenticationManager(authenticationManager);
	 	configurer.userDetailsService(userDetailsService);
	}

        @Override
	public void configure(AuthorizationServerSecurityConfigurer oauthServer) throws Exception {
		oauthServer.allowFormAuthenticationForClients();
	}

	@Override
	public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
		clients.inMemory().withClient("gigy").secret("secret").accessTokenValiditySeconds(expiration)
				.scopes("read", "write").authorizedGrantTypes("password", "refresh_token").resourceIds("resource");
	}
}
```

##### AuthorizationServerConfigurerAdapter

*ConfigurerAdapter* uses *UserDetailsService* in order to autheticate with user credentials. 

We have to create a class that implements *UserDetails* interface in order to provide a *UserDetailsService* for the oauth2 module.

In this example we are creating just one single user in memory, but the in the real world we should fetch users from datababase or from a web service

```java
public class User implements UserDetails {
	
	static final long serialVersionUID = 1L;
	
	private String username;
	
	private String password;
	
	private boolean enabled;

  public User (){
    this.username = "peter@example.com";
    this.password = "$2a$10$D4OLKI6yy68crm.3imC9X.P2xqKHs5TloWUcr6z5XdOqnTrAK84r";
    this.enabled = true;
  }

	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		List<GrantedAuthority> authorities = new ArrayList<GrantedAuthority>();
		
		return authorities;
	}

	@Override
	public boolean isAccountNonExpired() {
		return true;
	}

	@Override
	public boolean isAccountNonLocked() {
		// we never lock accounts
		return true;
	}

	@Override
	public boolean isCredentialsNonExpired() {
		// credentials never expire
		return true;
	}

	@Override
	public boolean isEnabled() {
		return enabled;
	}

	@Override
	public String getPassword() {
		return password;
	}

	@Override
	public String getUsername() {
		return username;
	}
}
```

And then we create the interface for accessing to the user.

```java
@Service("userDetailsService")
public class UserService implements UserDetailsService {
	
	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		return new User();
	}
}
```

Then we request credentials to the autorization server, to get an authorization token

```
curl -X "POST" "http://localhost:4010/oauth/token?grant_type=password&scope=read%2Bwrite&client_id=gigy&client_secret=secret&username=peter%40example.com&password=$2a$10$D4OLKI6yy68crm.3imC9X.P2xqKHs5TloWUcr6z5XdOqnTrAK84r%0A"
```

#### Play 2

```
There are two very different versions of OAuth: OAuth 1.0 and OAuth 2.0. Version 2 is simple enough to be implemented easily without library or helpers, so Play only provides support for OAuth 1.0.
```


#### Class for oauth resoruces

```java
public class ActionOauthAuthenticator extends Security.Authenticator { 
 ...
}
```

#### Authorize controller

```java
@Security.Authenticated(ActionOauthAuthenticator.class)
    public Result authorize() {
        ObjectNode result = Json.newObject();
        result.put("token", "$2a$10$D4OLKI6yy68crm.3imC9X.P2xqKHs5TloWUcr6z5XdOqnTrAK84r");
        return ok(result);
    }
```

#### Class for athenticated paths
```java
public class ActionAuthenticator extends Security.Authenticator { 
 ...
}
```

#### Athenticated controller
```java
@Security.Authenticated(ActionAuthenticator.class)
    public Result count() {
        ObjectNode result = Json.newObject();
        result.put("current_count", Integer.toString(counter.nextCount()));
        return ok(result);
    }
```