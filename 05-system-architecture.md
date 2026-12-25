# System Architecture

System architecture defines the major components of an application and how they interact. A well-designed architecture supports development, testing, deployment, maintenance, and scalability.

## Monolithic Architecture

A monolithic application contains its main backend components in one deployable unit.

Characteristics:
- Components are usually maintained in one codebase.
- Modules often share a database.
- Internal components commonly communicate through function calls.
- The application is generally built and deployed as a whole.

**Advantages**
- Simpler initial development and setup.
- Easier debugging and testing in many cases.
- Fast communication between internal components.
- Suitable for many small and medium-sized applications.

**Disadvantages**
- The codebase can become harder to maintain as it grows.
- Changes in one area may affect other areas.
- Individual modules generally cannot be deployed independently.
- Scaling individual components independently is more difficult.

## Microservices Architecture

Microservices divide an application into small, independently deployable services. Each service is responsible for a specific business capability.

Services commonly communicate through HTTP APIs or message brokers.

### Service Communication

- **Synchronous Communication:** A service sends a request and waits for a response.
- **Asynchronous Communication:** A service sends a message or event and continues without waiting for the receiving service to finish.

Example: An order service publishes an `OrderCreated` event. A notification service receives it and sends an email.

Common messaging tools include RabbitMQ and Apache Kafka.

Microservices commonly maintain separate databases or data stores for each service.

**Advantages**
- Services can be developed and deployed independently.
- High-traffic services can be scaled separately.
- A failure in one service does not necessarily bring down the entire system.
- Different teams can work on different services independently.

**Disadvantages**
- Operational complexity is higher.
- Network communication introduces latency and potential failures.
- Debugging across services is more difficult.
- Transactions spanning multiple services or databases are more complex.
- More advanced monitoring and logging are often required.

Microservices can suit large systems and organizations, but they introduce operational overhead and are not automatically better than a monolith.

## Layered Architecture

Layered Architecture divides an application into layers with distinct responsibilities.

A common backend structure includes:
1. **Presentation Layer:** Handles incoming requests and responses, often through controllers.
2. **Business Logic Layer:** Implements application rules and workflows, often through services.
3. **Data Access Layer:** Handles database queries and data persistence.
4. **Database:** Stores application data.

## Clean Architecture

Clean Architecture separates core business rules from external tools and technologies, such as frameworks, databases, and user interfaces.

Its key principle is that dependencies point inward: outer layers depend on inner layers, while core business logic does not depend on external infrastructure.

### Layered Architecture vs. Clean Architecture

Both approaches separate responsibilities, but they define dependency direction differently.

- **Layered Architecture:** Dependencies commonly flow from upper layers to lower layers.
- **Clean Architecture:** Dependencies point toward the inner layers, keeping core business logic independent of external technologies.

## Model-View-Controller (MVC)

MVC is an architectural pattern that separates an application into three components:

- **Model:** Represents data and related business rules.
- **View:** Presents information to the user.
- **Controller:** Handles input and coordinates interactions between the model and view.

### MVC vs. Layered Architecture

These approaches are not necessarily alternatives.

- **MVC** organizes responsibilities into Model, View, and Controller.
- **Layered Architecture** organizes an application into layers such as Presentation, Business Logic, and Data Access.

MVC can be used within the presentation layer of a layered application.

## Design Patterns

Design patterns are reusable approaches to common software design problems.

Common patterns for backend development:

### Singleton

Ensures that a class has only one instance and provides a shared access point to it.

Example: A shared configuration manager.

### Factory

Creates objects without requiring the calling code to know the exact construction details.

Example: Creating a payment provider based on the selected method, such as Zarinpal, Stripe, or PayPal.

### Observer

Notifies dependent objects when another object changes state.

Example: Notifying multiple components when an order's status changes.

### Strategy

Defines interchangeable algorithms for a task and allows one to be selected at runtime.

Example: Different shipping-cost strategies for standard, express, and free delivery.

### Repository

Separates data-access logic from business logic.

Example: An `OrderService` uses an `OrderRepository` instead of executing SQL queries directly.

### Dependency Injection (DI)

Provides a class with its dependencies from the outside instead of having the class create them itself.

Example:

```ts
class OrderService {
  constructor(
    private orderRepository: OrderRepository
  ) {}

  async createOrder(data: OrderData) {
    return this.orderRepository.create(data);
  }
}
```

Here, `OrderService` receives its repository dependency through its constructor.

**Note:** Dependency Injection is a technique for managing dependencies and is not exclusively a traditional design pattern.

## Scalability

Scalability is a system's ability to handle increasing workloads while maintaining acceptable performance.

### Vertical Scaling (Scale Up)

Increasing the resources of an existing server, such as CPU, RAM, or storage.

### Horizontal Scaling (Scale Out)

Adding more servers or application instances to distribute the workload.

Potential benefits:
- Increased capacity.
- Improved availability.
- Workload distribution.

Common challenges:
- Session management.
- Data consistency and synchronization.
- Load balancing.
- Managing shared state.

## System Design

System Design is the process of designing a software system to meet requirements while considering architecture, components, databases, communication, security, and scalability.

### System Design vs. System Architecture

- **System Architecture:** Defines the system's high-level structure and guiding principles.
- **System Design:** Covers the broader design process, including the decisions and details needed to meet system requirements.

### High-Level Design (HLD)

Describes the overall structure of the system:
- Which services are required?
- Which databases are needed?
- How do services communicate?
- Is caching required?
- How will the system scale?

### Low-Level Design (LLD)

Describes implementation-level details:
- Which classes and interfaces are needed?
- Which methods does each class provide?
- How do objects interact?
- Which design patterns are appropriate?
