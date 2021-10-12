# PostgreSQL

## **What is PostgreSQL?**

- Object-relational database system
- supports both SQL (relational) and JSON (non-relational) querying
- Uses and extends SQL
- **[Getting started](https://www.postgresql.org/docs/current/tutorial.html)**

Architectural Fundamentals

- uses a client/server model
- A server process (postgres), which manages the database files, accepts connections to the database from client applications, and performs database actions on behalf of the clients.
- The user's client (frontend) application that wants to perform database operations.

Creating database

```bash
createdb name
```

Remove database

```bash
dropdb name
```

Accessing interactive terminal

```bash
psql name
```

Best Practices

- [Google](https://cloud.google.com/sql/docs/postgres/best-practices)

Interview

- [IBM](https://www.ibm.com/cloud/blog/database-deep-dives-postgresql)