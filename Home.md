# Welcome to the wmpm.construction.company wiki!


## 1. Tutorials / Help
* MongoDB: [Install Guide](MongoDBSetup)
* Apache Camel: [Getting started with Camel](http://camel.apache.org/getting-started.html)
* Apache Camel: [Apache Camel Tutorials ](http://camel.apache.org/tutorials.html)
* Spring: [Common application.properties](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html): Common application properties (/ressources/application.properties)
* Spring: [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* Spring: [Accessing Data with MongoDB](https://spring.io/guides/gs/accessing-data-mongodb/)

## 2. Database  / Datamodels
Package: com.database

> All SQL-Databases are in-memory h2-Databases. They are always in CREATE-DROP-mode.
> At startup they are filled with test-data from /ressources/import.sql.

> **Beware**: For using ímport.sql: Each sql-Querry has to be in **one line**. If you split querries on multiple lines the script will fail.

* [Client Database](ClientDatabase)
* [Employee Database](EmployeeDatabase)