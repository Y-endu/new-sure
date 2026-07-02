Spring Boot backend

This is a minimal Spring Boot application (Maven, Java 17) with a sample /api/health endpoint. Run quickstart:

cd backend
mvn spring-boot:run

Default database connection (edit src/main/resources/application.properties) uses MySQL by default (edit to H2 for quick testing).

Notes:

- I created these files on branch feature/springboot-vue-scaffold. You can open a pull request from that branch to merge into main, or just use main directly.

Default datasource connection (edit src/main/resources/application.properties):

spring.datasource.url=jdbc:mysql://localhost:3306/ddmerchant?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=changeme

The application will listen on port 8080 by default.
