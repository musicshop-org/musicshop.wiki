### Create Quarkus Project
1.) Go to https://code.quarkus.io/ \
2.) Configure your application \
3.) Click on generate your application \
4.) Download the ZIP

![grafik](https://user-images.githubusercontent.com/84399387/168479030-a8c685e5-01a0-470b-a953-0ec471e27991.png)

### Build Application
mvn package (generates folder target/quarkus-app)

### Run App in JVM
java -jar target/quarkus-app/quarkus-run.jar

### Run App in dev-mode (for live updates):
mvn quarkus:dev

### Install OpenAPI extension
mvn quarkus:add-extension -Dextension="quarkus-smallrye-openapi"

### Access OpenAPI json
`http://<host>:<port>/q/openapi.json`

### Open Swagger UI (works only in dev mode):
`http://<host>:<port>/q/swagger-ui/`

### Install Postgres Driver Dependency
`<dependency>` \
    `<groupId>io.quarkus</groupId>` \
    `<artifactId>quarkus-jdbc-postgresql</artifactId>` \
`</dependency>`

### Install Panache
`<dependency>`\
   `<groupId>io.quarkus</groupId>` \
   `<artifactId>quarkus-hibernate-orm-panache</artifactId>` \
`</dependency>`


### Configure Datasource in Application Properties
`quarkus.datasource.db-kind = postgresql` \
`quarkus.datasource.username = <db_username> (e.g. postgres)` \
`quarkus.datasource.password = <db_password> (e.g. postgres)` \
`quarkus.datasource.jdbc.url = jdbc:postgresql://<host>:<port>/<db_name> (e.g jdbc:postgresql://localhost:5432/quarkus)` \
`quarkus.hibernate-orm.database.generation=<generation-mode> (e.g. drop-and-create, update)`

### Change Port in Application Properties
`quarkus.http.port=<port>`

