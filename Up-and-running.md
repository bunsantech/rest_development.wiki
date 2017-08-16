#### Spring Boot

##### Development

```
./gradlew bootRun
```

##### Production

Build Jar
```
./gradlew build
```

Launch Application
```
java -jar target/gs-rest-service-0.1.0.jar
```

#### Play 2

##### Development

Start SBT console 

```
sbt
```

In SBT console, run the application
```
[play-java-starter-example] $ run
```
# Get dependencies
````
$ mix deps.get
````

##### Production

In SBT console, run the dist command
```
[play-java-starter-example] $ dist
```

This produces a ZIP file containing all JAR files needed to run your application in the target/universal folder of your application.

Launch application

```
./bin/play-java-starter-example
```