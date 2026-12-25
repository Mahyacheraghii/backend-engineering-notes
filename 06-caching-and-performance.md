# Caching & Performance

The goal of performance optimization is to reduce response time and resource usage while maintaining performance as the number of users grows.

## Caching

Caching temporarily stores data that is likely to be requested again, allowing it to be retrieved faster.

Common examples:
- Frequently viewed product information.
- Category lists.
- User profile data.
- General application settings.

**Redis** is an in-memory data store that keeps data in RAM, enabling fast access.

### Caching Strategies

1. **Cache-Aside (Lazy Loading):**
   - The application checks the cache first.
   - On a cache hit, it returns the cached data.
   - On a cache miss, it fetches the data from the database, stores it in the cache, and returns it.

2. **Write-Through:** The application updates the cache and database as part of the same write operation.

3. **Write-Behind (Write-Back):** The application updates the cache first and writes the changes to the database later, usually asynchronously.

### Time to Live (TTL)

TTL defines how long cached data remains valid before it expires.

## Database Optimization

Database indexing and query optimization are covered in `02-database-management.md`.

## Load Balancing

Load balancing distributes incoming network traffic across multiple servers to prevent a single server from becoming overloaded.

Benefits:
- Distributes traffic across servers.
- Reduces excessive load on individual servers.
- Improves availability.
- Supports horizontal scaling.

## Connection Pooling

Connection Pooling reuses existing database connections instead of creating a new connection for every request.

Creating a database connection has time and resource costs. A connection pool maintains a set of reusable connections that requests can borrow when needed.

Example: Instead of opening a new PostgreSQL connection for every request, an application can maintain a pool of 10 connections.

Benefits:
- Reduces connection-establishment overhead.
- Reduces pressure on the database.
- Helps control the number of active connections.

**Connection Pooling vs. Caching:** Connection pooling manages database connections; caching temporarily stores data for faster retrieval.
