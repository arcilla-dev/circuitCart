# Scope and Traceability

---

## Required Features:
- Browse / Search
- Cart
- Checkout
- Receipt / Pickup Notice
- Order handling (admin)
- Stock / Product Management

---

## Exclusions (not now):
- Delivery Tracking
- Synchronization with Physical Inventory
- Client Reviews and Ratings
- Client Order Cancellations and Refund Requests
- Financial and Accounting Management
- Multi-branch inventory

---

## Trace table

| Feature | Story ID | Acceptance Condition |
| :--- | :--- | :--- |
| **Browse without logging in** | **US-01** | Given I am not logged in, When I open the products page, Then products show without a login prompt |
| **Filter by category** | **US-02** | Given the product list, When I select Resistors, Then only resistors show |
| **Search products** | **US-03** | Given the product list, When I search "Arduino" and filter In stock, Then only in-stock Arduino matches show |
| **Add products to cart** | **US-04** | Given the Arduino Uno page, When I tap Add to cart, Then the cart shows 1 Arduino Uno and the total  |
| **Modify cart quantities** | **US-05** | Given 1 Arduino Uno in my cart, When I change the quantity to 3, Then the cart shows 3 and the updated total |
| **See estimated Bill of Materials** | **US-06** | Given a cart with items, When I proceed to checkout, Then an estimated Bill of Materials shows each item, quantity, and total |
| **Place an order** | **US-07** | Given a cart with items, When I place the order(logged in, or guest with my details), Then an order confirmation with my order number shows  |
| **Choose a payment method** | **US-08** | Given the payment setup, When I select Gcash, The the order summary shows Gcash |
| **Receive a receipt** | **US-09** | Given an approved order, When it is processed, Then I receive a receipt with order number, items, and total |
| **Get pickup notification** | **US-10** | Given an approved order, When the admin marks it ready, Then I get a pickup notification |
| **View orders chronologically** | **US-11** | Given orders placed at different times, When I open the orders list, Then orders show oldest first  |
| **Approve or deny orders** | **US-12** | Given a pending order, when I tap Approve, Then the status shows approved and the client is notified |
| **Manage products** | **US-13** | Given the admin product page, When I save a new product, Then it appears in the product list |
| **Monitor and restock low-stock items** | **US-14** | Given products at or below the stock level, When I open the inventory page, Then they are listed as low in stock |
