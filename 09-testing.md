# Testing

Testing verifies that different parts of an application behave as expected and produce correct results.

## Unit Testing

Tests the smallest independently testable parts of a program, such as individual functions or methods.

Unit tests usually isolate the unit from external dependencies, such as databases or APIs.

Common tools: Jest, Vitest.

## Integration Testing

Tests how multiple components or modules work together, such as a service interacting with a database.

## End-to-End (E2E) Testing

Tests a complete application flow from beginning to end, often simulating the actions of a real user.

Example:
1. The user logs in.
2. The user adds a product to the cart.
3. The user places an order.
4. The payment is processed.
5. The order is recorded in the system.

Common tool: Playwright.

## API Testing

Tests APIs by sending requests and checking their responses.

Typical checks include:
- HTTP status codes.
- Response body and headers.
- Response time.
- Input validation.
- API behavior under error conditions.

Common tools: Postman, Supertest.

API testing is a testing activity, not a separate testing level. It can be performed as part of unit or integration testing.

## Mocking

Mocking replaces a real dependency with a simulated version during testing.

Example: An order service uses a payment provider. Instead of processing a real payment during every test, the payment service is mocked to return a controlled response.

Why use mocking?
- Avoid dependencies on external services.
- Make tests faster.
- Control different response scenarios.
- Prevent real operations, such as payments.

## Load Testing

Load Testing evaluates system performance under a specified amount of traffic or concurrent activity.

It helps identify performance issues and system capacity limits.

Common checks:
- How many requests can the server handle?
- What is the response time?
- Do requests fail under load?
- How much CPU and RAM are used?

Important terms:
- **Load:** The amount of work or traffic applied to the system.
- **Throughput:** The number of requests or operations processed per unit of time.
- **Latency:** The time required to receive a response.
- **Bottleneck:** A component that limits the performance of the overall system.

Common tool: k6.
