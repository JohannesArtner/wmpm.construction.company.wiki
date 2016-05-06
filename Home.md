# Welcome to the wmpm.construction.company wiki!

## 1. Database  / Datamodels
Package: com.database

> All SQL-Databases are in-memory h2-Databases. They are always in CREATE-DROP-mode.
> At startup they are filled with test-data from /ressources/import.sql.

> **Beware**: For using ímport.sql: Each sql-Querry has to be in **one line**. If you split querries on multiple lines the script will fail.

* [Client Database](ClientDatabase)
* [Employee Database](EmployeeDatabase)