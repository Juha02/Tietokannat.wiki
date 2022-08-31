# Asennus
Suositeltu Windows-asennuspaketti löytyy osoitteesta [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/)

Asennushakemisto on `C:\Program Files\PostgreSQL\10` ja datahakemisto on `C:\Program Files\PostgreSQL\10\data`

Versio 10.18 (viimeisin virallisesti Windows 10:lle tuettu) `Postgress`- käyttäjän salasana on `Q2werty` Palvelin kuuntelee TCP-porttia `5432`, versio 14 TCP-porttia `5433` tietokantojen oletusaakkostus (locale) `Finnish, Finland`

| Asetus | Arvo |
|---|---|
Installation Directory | `C:\Program Files\PostgreSQL\10`
Server Installation Directory | `C:\Program Files\PostgreSQL\10`
Data Directory | `C:\Program Files\PostgreSQL\10\data`
Database Port | `5432`
Database Superuser | postgres
Operating System Account | NT AUTHORITY\NetworkService
Database Service | postgresql-x64-10
Command Line Tools Installation Directory | `C:\Program Files\PostgreSQL\10`
pgAdmin4 Installation Directory | `C:\Program Files\PostgreSQL\10\pgAdmin 4`
Stack Builder Installation Directory | `C:\Program Files\PostgreSQL\10`

```Installation Directory: C:\Program Files\PostgreSQL\14
Server Installation Directory: C:\Program Files\PostgreSQL\14
Data Directory: C:\Program Files\PostgreSQL\14\data
Database Port: 5433
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-14
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\14
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\14\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\14
Installation Log: C:\Users\Juha\AppData\Local\Temp\install-postgresql.log
```


### Stackbuilder komponentit
Valitut komponentit
* Language Pack v. 2
* PGBouncer
* Slony-I
* PostGIS v.3
* Apache web server
* Ajurit (Npqsql, JDBC, ODBC 64)

| Asetus | Arvo |
|---|---|
Web-palvelun hakemisto | `C:\Program Files (x86)\edb\pem\httpd`, Portti `8080`
.Net-ajurien asennushakemisto | `C:\Program Files (x86)\PostgreSQL\Npgsql`
PGBouncerin hakemisto | `C:\Program Files (x86)\PgBouncer`, Kuuntelee porttia `6432`
JDBC-ajurin hakemisto | `C:\Program Files (x86)\PostgreSQL\pgJDBC`

## PGAdmin 4