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

