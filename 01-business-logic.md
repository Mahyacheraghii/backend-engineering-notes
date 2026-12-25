# Business Logic

Business Logic (or domain logic) is the set of rules that determines how an application processes data and makes decisions to achieve a business objective. It defines what should happen when a user performs an action and which conditions must be satisfied before an operation is completed.

Business logic typically includes:

- **Validating domain rules:** For example, an order cannot be created without at least one item.
- **Making decisions:** For example, selecting free, standard, or express shipping.
- **Calculating results:** For example, calculating totals, discounts, taxes, inventory changes, or due dates.
- **Coordinating workflows:** For example, reserving inventory, creating an order, charging a customer, and sending a confirmation.
- **Enforcing policies:** For example, preventing a suspended user from placing an order or allowing only an account owner to view private records.

## Where Business Logic Belongs

Business logic should generally stay outside HTTP controllers and the user interface. Controllers and API handlers are responsible for receiving requests and returning responses. Database code is responsible for persistence. Business logic should instead be implemented in a dedicated application or domain layer.

A common request flow is:

1. A controller receives an HTTP request.
2. The controller validates transport-level input and passes it to a service.
3. The service applies business rules.
4. The service communicates with repositories or external services.
5. The controller formats the result as an HTTP response.

For example, when a customer places an order:

- The controller extracts and validates the request body.
- The order service checks that the customer is allowed to place the order.
- The inventory service or repository verifies stock availability.
- The order total is calculated.
- The payment system processes the payment.
- The order is saved.
- A confirmation event or email job is created.

## Business Rules vs. Technical Rules

Business rules describe requirements that come from the organization or domain. Technical rules describe implementation concerns.

| Business rule | Technical rule |
|---|---|
| A customer receives a 10% discount after ten completed orders. | A database query retrieves the customer's completed order count. |
| An order cannot be submitted after its checkout session expires. | The HTTP request is rejected with `410 Gone`. |
| Stock must not become negative. | A database transaction prevents conflicting inventory updates. |

Keeping these concerns distinct makes the system easier to understand and change.

## Services and Domain Models

Business logic is commonly organized with:

- **Domain models:** Represent core concepts such as `Order`, `Customer`, or `Invoice` and encapsulate behavior related to those concepts.
- **Services:** Coordinate workflows that involve multiple models or external components.
- **Repositories:** Abstract database access so business logic does not need to depend directly on SQL or an ORM.
- **Domain events:** Represent important outcomes, such as `OrderPlaced` or `PaymentFailed`, that other parts of the application may react to.

The implementation may be an explicit domain layer, or in a smaller application, a set of clearly defined service classes. The important goal is to keep business decisions centralized and independent of framework or transport details.

## Example

```ts
async function placeOrder(
  customerId: string,
  items: OrderItem[]
) {
  if (items.length === 0) {
    throw new Error("An order must contain at least one item.");
  }

  const customer = await customerRepository.findById(customerId);

  if (!customer || customer.isSuspended) {
    throw new Error("The customer cannot place an order.");
  }

  await inventoryService.reserve(items);

  const total = calculateOrderTotal(items);
  const order = await orderRepository.create({
    customerId,
    items,
    total,
  });

  await jobQueue.add("send-order-confirmation", {
    orderId: order.id,
  });

  return order;
}
```

This example centralizes the workflow and rules needed to place an order. Delivery formats, framework-specific handlers, and direct database SQL can remain in the surrounding application layers.

## Key Benefits

Keeping business logic organized provides several benefits:

- It reduces duplication between APIs, background jobs, and other entry points.
- It makes domain rules easier to find and change.
- It keeps controllers and database code smaller.
- It allows business workflows to be tested without using the HTTP layer.
- It reduces the risk that the same rule is implemented differently in multiple places.
