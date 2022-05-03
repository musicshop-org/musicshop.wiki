# Setup OpenAPI on WildFly Server

After starting the WildFly with the standalone.bat you can reach the server on `http://localhost:9990/`.

Now we need to do some OpenAPI configurations.

## 1. Navigate
On the Homepage navigate to the tab `Configuration` then on the left tabs `Subsystems` -> `MicroProfile Config` then click on **View**.

## 2. Add configuration values
To add configurations values you just have to clock on the **Add** button on the right side of the your view.
![image](https://user-images.githubusercontent.com/93211011/166436279-42730308-6231-455b-be46-e6318afaea33.png)

_**Config Source**_

Name -> Enter a name for your configuration e.g. "OpenAPI"\
Source -> Select "Properties"

![image](https://user-images.githubusercontent.com/93211011/166436531-09e5262a-e003-48b5-9db3-1114859f723d.png)

`Next`

_**Attributes**_

Now you need to add the following three Properties\
(Note: Press ↵ to add and ⌫ to remove them.)

* mp.openapi.extensions.enabled=true
* mp.openapi.extensions.path=/openapi
* mp.openapi.extensions.servers.relative=true

It should look like this then 
![image](https://user-images.githubusercontent.com/93211011/166437032-621d2f60-c576-43ca-9722-d20daf2dfba3.png)

`Next`

_**Ordinal**_

You can leave Ordinal empty :)

`Finish`

## 3. Check entry
Now you should have an entry like in the following picture.

![image](https://user-images.githubusercontent.com/93211011/166437973-ec520df6-402a-481f-85be-a36fd2cdc42e.png)

# Project backend dependencies

### Gradle
**Mandatory**
* implementation 'io.swagger.core.v3:swagger-jaxrs2:2.0.0'
* implementation 'io.swagger.core.v3:swagger-jaxrs2-servlet-initializer:2.0.0'

**Optional**
* implementation 'org.webjars:swagger-ui:3.23.2'

### Maven
**Mandatory**
    `<dependency>`
      `<groupId>io.swagger.core.v3</groupId>`
      `<artifactId>swagger-jaxrs2</artifactId>`
      `<version>2.0.0</version>`
    `</dependency>`
    `<dependency>`
      `<groupId>io.swagger.core.v3</groupId>`
      `<artifactId>swagger-jaxrs2-servlet-initializer</artifactId>`
      `<version>2.0.0</version>`
    `</dependency>`

**Optional**
```xml
    <dependency>
        <groupId>org.webjars</groupId>
        <artifactId>swagger-ui</artifactId>
        <version>3.23.2</version>
    </dependency>
```

# Viewing OpenAPI
After setting up the above two points you can start your WildFly Remote Deployment\
Visit the link `http://localhost:8080/musicshop-1.0/api/openapi.json`

Enjoy the unformatted JSON ;) (non-Firefox users) 
