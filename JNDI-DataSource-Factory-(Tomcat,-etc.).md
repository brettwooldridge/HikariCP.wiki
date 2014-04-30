HikariCP includes a JNDI DataSource factory that can be used with Tomcat or other containers.

Example (Tomcat) configuration:
```xml
<Resource name="jdbc/exampleDS" 
          auth="Container"
          type="javax.sql.DataSource"
          factory="com.zaxxer.hikari.HikariJNDIFactory"
          maximumPoolSize="16"
          username="postgres"
          password="password"
          driverClassName="org.postgresql.Driver"
          jdbcUrl="jdbc:postgresql://localhost/demodb"/>
```
