## Monolith

1. No distributed systems
2. No scalability

## Chaos
1. Polly
[Polly demo](https://github.com/martintmk/resilience-demo)
2. [resilience-and-chaos-engineering](https://devblogs.microsoft.com/dotnet/resilience-and-chaos-engineering/)
3. [building-resilient-cloud-services-with-dotnet-8](https://devblogs.microsoft.com/dotnet/building-resilient-cloud-services-with-dotnet-8/)



## Challenges

### **1. Payment Gateway Scenarios**
1. **Payment Gateway Downtime**:
   - Simulate the payment gateway being unavailable or unresponsive.
   - Expected outcome: Retry mechanisms or fallback gateways should handle failures gracefully.

2. **Delayed Gateway Responses**:
   - Introduce artificial latency in the payment gateway response.
   - Expected outcome: Timeouts and retries should not result in double charges or session timeouts.

3. **Incorrect Payment Status**:
   - Inject a scenario where the gateway sends incorrect statuses (e.g., `PENDING` instead of `SUCCESS`).
   - Expected outcome: The system should reconcile transactions asynchronously.

4. **Partial Payment Data Loss**:
   - Simulate partial data corruption or loss during payment processing (e.g., missing customer ID or amount).
   - Expected outcome: Validation and error recovery mechanisms should prevent incomplete transactions.

5. Payment service latency: What happens if the payment gateway experiences high latency?

---

### **2. Order Management Scenarios**
1. **Order Placement Delays**:
   - Inject latency in the order management service or database.
   - Expected outcome: The front end should display a spinner or provide feedback, ensuring a smooth user experience.

2. **Stock Availability Errors**:
   - Simulate inconsistency in inventory status (e.g., stock marked available in one service but unavailable in another).
   - Expected outcome: Orders should not proceed if stock is genuinely unavailable.

3. **Double Order Placement**:
   - Trigger multiple API calls for the same order.
   - Expected outcome: Idempotency mechanisms should prevent duplicate orders.

---

### **3. Inventory and Fulfillment Scenarios**
1. **Inventory Database Downtime**:
   - Simulate database unavailability for inventory updates.
   - Expected outcome: Cached inventory data or a fallback mechanism should handle temporary issues.

2. **Fulfillment Service Unavailability**:
   - Shut down the fulfillment service or introduce significant delays.
   - Expected outcome: Orders should remain in a queue until the service recovers.

3. **Race Conditions**:
   - Simulate concurrent updates to inventory (e.g., two users purchasing the last available item simultaneously).
   - Expected outcome: Atomic operations or locks should ensure correct inventory counts.

---

### **4. Payment System Scenarios**
1. **Currency Conversion Service Failure**:
   - Simulate the unavailability of third-party currency conversion APIs.
   - Expected outcome: Transactions in unsupported currencies should be blocked or converted using cached rates.

2. **Fraud Detection System Latency**:
   - Inject latency in fraud detection services.
   - Expected outcome: Transactions should proceed asynchronously or queue for later analysis.

3. **Double Spending Scenarios**:
   - Test simultaneous payment attempts for the same order.
   - Expected outcome: Payment systems should detect and block duplicate attempts.

---

### **5. User Account and Session Scenarios**
1. **Session Token Expiry**:
   - Simulate token expiration during payment or checkout.
   - Expected outcome: The system should prompt the user to log in again without losing cart data.

2. **Account Service Downtime**:
   - Disable the account service to simulate login and profile fetch issues.
   - Expected outcome: Anonymous checkouts or cached data should allow continued operation.

3. **Concurrent Login Attempts**:
   - Simulate multiple simultaneous login attempts for the same account.
   - Expected outcome: Alert or block suspicious activity while allowing legitimate access.

---

### **6. Messaging and Notifications Scenarios**
1. **Message Queue Latency**:
   - Inject delays in message queues (e.g., Kafka or RabbitMQ) for order confirmation messages.
   - Expected outcome: Users should not see duplicate messages or incomplete order statuses.

2. **Message Loss**:
   - Drop messages for critical events like payment success or order dispatch.
   - Expected outcome: The system should retry or reconcile lost events.

---

### **7. Network and Infrastructure Scenarios**
1. **Network Partition**:
   - Simulate a network partition between services (e.g., payment service and order service).
   - Expected outcome: Circuit breakers or fallback logic should handle partitions gracefully.

2. **Service Resource Exhaustion**:
   - Introduce CPU or memory stress to key services (e.g., database or payment service).
   - Expected outcome: Services should scale or recover without affecting the user experience.

3. **DNS Failure**:
   - Simulate DNS resolution failures for external APIs or microservices.
   - Expected outcome: Retry mechanisms or backup DNS should ensure continuity.

---

### **8. Third-Party Dependency Scenarios**
1. **Third-Party API Downtime**:
   - Simulate unavailability of third-party services (e.g., shipping providers, tax calculation APIs).
   - Expected outcome: System should degrade gracefully with cached or default values.

2. **Rate Limiting**:
   - Simulate rate limiting from third-party APIs.
   - Expected outcome: Retry mechanisms should respect rate limits without overwhelming the service.

3. **Data Consistency Issues**:
   - Simulate inconsistent data from third-party services.
   - Expected outcome: Data validation should ensure correctness before use.

---

### **9. Load and Stress Scenarios**
1. **Flash Sale Traffic Spike**:
   - Simulate a high number of concurrent requests (e.g., during a flash sale or Black Friday event).
   - Expected outcome: The system should autoscale or throttle non-critical requests.

2. **Heavy Database Reads/Writes**:
   - Introduce load to the database to simulate heavy read/write operations.
   - Expected outcome: Query optimization and caching mechanisms should ensure consistent performance.

---
### **10. Misc**

1. How does the application behave if the database becomes temporarily unavailable? 
2. What happens if the payment gateway experiences high latency?
3. How resilient is the application to unexpected failures?


