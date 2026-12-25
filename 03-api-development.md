# API Development

## Application Programming Interface (API)

An API defines how software components communicate. It can connect a frontend to a backend or allow different backend services to communicate.

## HTTP Request and Response

An HTTP request typically contains:
- **Method:** The operation being requested.
- **URL:** The target resource.
- **Headers:** Metadata about the request.
- **Body:** Data sent with the request.
- **Query Parameters:** Optional values included in the URL.

An HTTP response typically contains:
- **Status Code:** The result of the request.
- **Headers:** Metadata about the response.
- **Body:** The returned data or error details.

## Middleware

Middleware is code that runs during the request-response cycle, usually before the main request handler.

Common uses include:
- Authentication and authorization checks.
- Rate limiting.
- Parsing JSON request bodies.
- Logging requests.

Middleware can stop request processing and return a response directly, such as `401 Unauthorized`.

## Error Handling

Error handling manages unexpected situations and prevents failures from producing uncontrolled application behavior.

- **Synchronous errors:** Occur during normal, non-asynchronous code execution.
- **Asynchronous errors:** Occur during asynchronous operations, such as API calls or database queries.

## Data Transfer Object (DTO)

A DTO is a structured object that defines which data is transferred between parts of a system.

For example, a user response DTO can exclude sensitive fields such as the password hash before data is sent to the frontend.

## REST API

REST (Representational State Transfer) is an architectural style for designing APIs. It uses a set of constraints to make APIs consistent and predictable.

### Core Terminology

- **Resource:** The entity being accessed, such as a user or product.
- **Endpoint:** The URL used to access a resource.
- **HTTP Method:** Defines the operation performed on a resource.
  - `GET`: Retrieve data.
  - `POST`: Create a resource or trigger an operation.
  - `PUT`: Replace a resource.
  - `PATCH`: Partially update a resource.
  - `DELETE`: Remove a resource.
- **Statelessness:** Each request contains the information needed to process it. The server does not rely on stored client session state to understand the request.
- **Idempotency:** Repeating the same request has the same intended effect as making it once. `GET`, `PUT`, and `DELETE` are defined as idempotent methods; `POST` is generally not.

## GraphQL

GraphQL is a query language and runtime for APIs. Clients specify the data they need, and the server returns the requested fields.

It can be useful when different clients, such as web, Android, and iOS applications, need different combinations of data.

**Main advantage:** It can reduce over-fetching by allowing clients to request only the fields they need.

### GraphQL vs. REST

- **REST:** Commonly exposes multiple resource-oriented endpoints with predefined response structures.
- **GraphQL:** Commonly exposes a single endpoint where clients describe the data they need.

GraphQL does not replace REST in every situation. REST is often simpler and works well for resource-oriented APIs. GraphQL can be useful when clients need flexible queries across related data. The choice depends on application requirements, caching, complexity, and team needs.

## WebSockets

WebSockets provide a persistent, bidirectional (full-duplex) connection between a client and a server.

They are useful when the server needs to send real-time data without waiting for a new client request.

Common use cases:
- Chat applications.
- Live dashboards.
- Real-time notifications.
- Online games.

A WebSocket connection begins with a handshake that upgrades an HTTP connection to the WebSocket protocol.

## API Design

Good API design makes an API predictable, consistent, maintainable, and easy to use.

Important considerations:
1. Naming conventions.
2. Pagination (offset-based or cursor-based).
3. Filtering.
4. Sorting.
5. Consistent response structure.
6. Error handling.

## API Documentation

API documentation explains available endpoints, parameters, request formats, responses, and errors.

Common tools include Swagger/OpenAPI and Postman.

## API Versioning

Versioning allows an API to evolve while managing changes that may affect existing clients.

Example:
- `GET /api/v1/users`
- `GET /api/v2/users`

Important terms:
- **Backward Compatibility:** New changes continue to work with older clients.
- **Breaking Change:** A change that may cause existing clients to stop working correctly.
- **Deprecation:** A notice that a feature or API version is planned for removal.

Versioning helps teams introduce breaking changes gradually, support older clients during migration, and communicate planned changes.

## Rate Limiting

Rate limiting restricts how many requests a client can send within a specified time window.

Example:
- Maximum: 5 requests.
- Time window: 1 minute.
- Common response when the limit is exceeded: `429 Too Many Requests`.

Important terms:
- **Rate Limit:** The maximum number of allowed requests.
- **Time Window:** The period over which requests are counted.
- **Throttling:** Controlling or reducing the rate of incoming requests.
- **IP-based Limiting:** Applying limits based on a client's IP address.
- **Token Bucket:** An algorithm commonly used to implement rate limiting.
- **Redis:** Can store and manage request counters in a shared, fast data store.
