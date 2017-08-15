### Spring boot

#### Change application port

In file *application.properties* setup the port in which the service will be listening

Development and Production
```
server.port = 4010
```

### Play 2
#### Change application port
##### Development

In sbt console
```
[play-java-starter-example] $ run 4010
```

##### Production

In file *application.conf* setup the port in which the service will be listening

```json
play.server {
    http {
        address = 127.0.0.1
        port = 4020
    }
}
```