#### Spring Boot

Integration its made with a starter.

Adding dependencies

```
dependencies {
    compile("org.mybatis.spring.boot:mybatis-spring-boot-starter:1.3.1-SNAPSHOT")
}
```

##### Quick Setup

As you may already know, to use MyBatis with Spring you need at least an SqlSessionFactory and at least one mapper interface.

MyBatis-Spring-Boot-Starter will:

- Autodetect an existing DataSource.
- Will create and register an instance of a SqlSessionFactory passing that DataSource as an input using the SqlSessionFactoryBean.
- Will create and register an instance of a SqlSessionTemplate got out of the SqlSessionFactory.
- Autoscan your mappers, link them to the SqlSessionTemplate and register them to Spring context so they can be injected into your beans.

##### Configuration

As any other Spring Boot application a MyBatis-Spring-Boot-Application configuration parameters are stored inside the application.properties

```
mybatis.type-aliases-package=com.example.domain.model
mybatis.type-handlers-package=com.example.typehandler
mybatis.configuration.map-underscore-to-camel-case=true
mybatis.configuration.default-fetch-size=100
mybatis.configuration.default-statement-timeout=30
```

#### Using an SqlSession

An instance of a SqlSessionTemplate is created and added to the Spring context, so you can use the MyBatis API letting it be injected into your beans like follows:

```java
@Component
public class CityDao {

	private final SqlSession sqlSession;

	public CityDao(SqlSession sqlSession) {
		this.sqlSession = sqlSession;
	}

	public City selectCityById(long id) {
		return this.sqlSession.selectOne("selectCityById", id);
	}
}
```
#### Play 2

Integration its made using a play module *MyBatisPlay*

Adding dependencies

To install MyBatisPlay add it as a dependency in your dependencies.yml file:

```
require:
      - play -> mybatisplay {version}
```

##### Configuration

Define these minimum settings in application.conf

```
db.url=jdbc:mysql://localhost:3306/mydb
db.driver=com.mysql.jdbc.Driver
db.user=dbuser
db.pass=dbpass
```

#### MyBatis configuration location

```
mybatis.configuration=mybatis/configuration.xml
```

```xml
<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC" />
      <dataSource type="POOLED">
        <property name="driver" value="${driver}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${user}"/>
        <property name="password" value="${pass}"/>
      </dataSource>
    </environment>
  </environments>
</configuration> 
```

#### Using an SqlSession

You can get access to a SqlSessionFactory anywhere in your code by simply caling *IbatisSessionFactory.get()*

```java
SqlSession session = IbatisSessionFactory.get().openSession();
```