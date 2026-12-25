# Database Management

## Database Types

### SQL (Relational) Databases

SQL databases store structured data in tables with predefined schemas. They are useful when data relationships and consistency are important.

Examples: PostgreSQL, MySQL.

- **Table:** A structure containing rows and columns.
- **Row:** A record.
- **Column:** A field or attribute of a record.

Common use cases include banking systems, ticketing platforms, and e-commerce applications.

### NoSQL Databases

NoSQL databases support different data models, such as documents and key-value pairs. They are often useful when data structures are flexible or do not fit naturally into relational tables.

Examples:
- **MongoDB:** A document-oriented database that stores BSON documents, commonly represented in JSON-like form.
- **Redis:** An in-memory data store used for caching, sessions, and other data-storage needs.

Common use cases include messaging systems, social platforms, and applications that manage varied or rapidly changing data.

## Data Modeling and Database Design

- **Data Modeling:** Defines entities, attributes, relationships, and constraints.
- **Database Design:** Translates the data model into a database structure, such as tables, columns, and keys.

## Normalization

Normalization organizes relational data to reduce redundancy and prevent data inconsistencies.

## Relationships and Keys

Common relationship types:
- **One-to-One:** One record is related to one other record.
- **One-to-Many:** One record is related to multiple records.
- **Many-to-Many:** Multiple records on each side can be related. A junction table is commonly used to implement this relationship.

Keys:
- **Primary Key:** Uniquely identifies each record in a table.
- **Foreign Key:** References a key, usually the primary key, in another table.

## Indexing

An index is a data structure that helps a database find records faster.

- Index frequently queried fields when it improves query performance.
- Indexes require additional storage.
- Indexes can slow down write operations because they must also be maintained during inserts, updates, and deletes.

## Transactions and ACID

A transaction is a group of database operations treated as one logical unit. Either all operations succeed, or none of them are applied.

Example: A bank transfer requires subtracting money from one account and adding it to another. If either operation fails, the transaction can be rolled back to prevent inconsistent data.

ACID properties:
1. **Atomicity:** All operations succeed, or none are applied.
2. **Consistency:** A transaction preserves database rules and constraints.
3. **Isolation:** Concurrent transactions do not interfere in a way that produces invalid results.
4. **Durability:** Committed changes remain saved, even after a system failure.

## Query Optimization

Query optimization improves database query performance and resource usage.

Common techniques:
- Retrieve only the required fields.
- Use indexes appropriately.
- Apply pagination to large result sets.
- Avoid redundant or unnecessary queries.
- Use `EXPLAIN` to inspect the query execution plan.

## Database Migrations

Migrations track and apply database schema changes over time, such as creating tables or adding columns.

They provide a controlled, versioned alternative to making manual changes and may support rollback operations.

Common tools:
- Prisma Migrate
- TypeORM Migrations
- Sequelize Migrations
- Knex
