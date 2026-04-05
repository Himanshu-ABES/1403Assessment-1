# JDBC JPA Hibernate Demo

This repository contains a Java persistence demo built with JDBC, JPA, and Hibernate.

## Project Background

This project was created during Capgemini training on 14 March as Assessment 1.

## Overview

The project demonstrates how to:

- model entity relationships using JPA annotations,
- implement the DAO pattern for persistence operations,
- connect Hibernate/JPA to a PostgreSQL database,
- run simple data-entry and query operations from a console client.

## Tech Stack

- Java 17
- Maven
- Hibernate ORM 6.4.4.Final
- Jakarta Persistence API 3.1.0
- PostgreSQL JDBC Driver 42.7.10
- JUnit (test scope)

## Functional Scope

- Add a new order for an existing customer.
- Fetch an order by order ID.
- Fetch all orders by customer name.

## Project Structure

- `src/main/java/com/abes/entity`
  - `Customer.java` and `Order.java` entity models
- `src/main/java/com/abes/dao`
  - `OrderDao.java` interface and `OrderDaoImpl.java` implementation
- `src/main/java/com/abes/client`
  - `DaoClient.java` console-based menu client
- `src/main/resources/META-INF`
  - `persistence.xml` JPA/Hibernate configuration (local only; ignored in git)

## Prerequisites

- JDK 17+
- Maven 3.8+
- PostgreSQL running locally or remotely

## Setup Instructions

1. Clone the repository.
2. Create and configure your local database.
3. Update your local `persistence.xml` with your JDBC URL, username, and password.
4. Build the project:

```bash
mvn clean compile
```

5. Run the console client from your IDE or via Maven exec plugin.

## Database Notes

- Default database name used in config: `abesdb`
- `Order` records require an existing `Customer` record (`customer_id` foreign key).

## Security and Secret Management

Sensitive files are excluded in `.gitignore` to reduce accidental secret leaks, including:

- `src/main/resources/META-INF/persistence.xml`
- `.env` and `.env.*` files
- private key/certificate files (`*.pem`, `*.key`, `*.jks`, `*.p12`, etc.)

If a sensitive file was already tracked previously, untrack it once:

```bash
git rm --cached src/main/resources/META-INF/persistence.xml
```

Then commit the `.gitignore` update.

## Learning Purpose

This project is intended for training and assessment purposes to practice ORM fundamentals and DAO-based data access patterns.
