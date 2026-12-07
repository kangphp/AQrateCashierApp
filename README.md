# AQrate Cashier App

A Java desktop point-of-sale portfolio project exploring retail transactions, inventory, suppliers and reporting.

## Architecture

```mermaid
flowchart LR
  D[Driver] --> V[Swing views]
  V --> C[Controllers]
  C --> M[Models and DAO]
  M --> DB[(MySQL via JDBC)]
  C -. reporting .-> S[Export and print services]
```

Logical module overview based on source layout, not a verified call graph.

| Component | Location |
| --- | --- |
| Entry point and login | [Driver.java](src/main/java/Driver.java) |
| Desktop UI | [views](src/main/java/views) |
| Business workflows | [controllers](src/main/java/controllers) |
| Domain and data access | [models](src/main/java/models), [dao](src/main/java/dao) |
| Database configuration | [DatabaseUtil](src/main/java/utils/DatabaseUtil.java) |
| Reporting | [services](src/main/java/services) |
| Build | [pom.xml](pom.xml) |

## Technology stack

Java 17, Swing, FlatLaf, MySQL/JDBC, Maven, JasperReports and Apache POI. Dependency versions are declared in the Maven POM.

## Local development setup

1. Install JDK 17, Maven and a local MySQL server.
2. Clone the repository and enter its directory.
3. Create a disposable local database and a dedicated least-privilege development account.
4. Inspect the [SQL scripts](src/main/resources/sql). Establish the prerequisite schema before applying migrations in order. Never apply these to production data.
5. Configure the local classpath resource `config.properties` using your own `db.url`, `db.user`, `db.password` and `db.driver`. Never commit real credentials.
6. Run `mvn clean package` and resolve any dependency/build failures. Launch the `Driver` main class from an IDE configured with Maven dependencies.
7. Configure an authorized demo account using the applicable schema.

## Portfolio demonstration

Use synthetic data: create a category and item, receive stock, complete a sample sale, review inventory and sales reports, then demonstrate receipt printing and spreadsheet export where supported. Verify totals and stock movement before presenting results.

## Limitations and maintenance

This is a development application, not a certified payment or production retail system. Review database configuration, authentication, query parameterization, resource cleanup, transaction consistency and dependency compatibility before deployment. Payment methods in the UI are not evidence of verified payment-provider integration.

Static review covered the Maven POM, Driver, DatabaseUtil, Database model and source layout. Build, database initialization and UI workflow tests remain outstanding.

The previous README identifies the project as MIT licensed; confirm the applicable license before redistribution.
