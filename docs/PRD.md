# PRD — Delivery Management SaaS

**Version:** 1.0  
**Status:** Initial document  
**Type:** Product Requirements Document (PRD)

---

# 1. Product vision

## 1.1. Summary

The product will be a multi-tenant SaaS platform that allows food-service establishments to create and manage their own delivery stores.

Each establishment will be able to register its products, organize categories, configure add-ons and product options, make a virtual store available through a public link, and receive orders directly from customers.

The platform will also offer an admin panel to manage orders, customers, payments and order status updates.

The goal is to offer a simple and affordable solution so that small and medium-sized establishments have their own online sales channel, without depending exclusively on marketplaces.

## 1.2. Problem

Small and medium-sized food-service establishments frequently depend on marketplaces or manual processes to receive orders.

The main problems include:

- Dependence on intermediary platforms.
- Costs and commissions on sales.
- Lack of control over the sales channel.
- Difficulty organizing products and add-ons.
- Orders received through different channels, with no centralization.
- Lack of a purchasing experience of their own for customers.
- Difficulty tracking the progress of orders.

## 1.3. Proposed solution

Provide a platform on which the establishment can:

1. Create its account and register its company.
2. Configure its delivery store.
3. Register categories, products and add-ons.
4. Make a public link available to its customers.
5. Receive orders through its own website.
6. Manage orders in an admin panel.
7. Manage customers and consult their order history.
8. Record and track payments.
9. Update the progress of orders through to completion.

---

# 2. Product goals

## 2.1. Main goals

- Allow establishments to create their own virtual delivery store.
- Centralize the management of received orders.
- Simplify the administration of products, categories and add-ons.
- Offer a simple purchasing experience for customers.
- Allow online payments and payments made upon delivery.
- Reduce dependence on marketplaces.
- Offer a scalable platform for different establishments.

## 2.2. Success indicators

| Indicator | Goal |
|---|---|
| Store activation | Stores manage to configure and publish their store |
| Conversion | Visitors manage to complete orders |
| Availability | Store and panel remain accessible |
| Reliability | Orders are not duplicated or lost |
| Usability | Operators can manage orders without complex training |
| Retention | Establishments keep using the platform |

Quantitative targets will be defined later, based on the first users and usage data.

---

# 3. Target audience

## 3.1. Main audience

Food-service establishments that run their own delivery, including:

- Burger joints.
- Pizzerias.
- Snack bars.
- Restaurants.
- Açaí shops.
- Dessert shops.
- Cookie shops.
- Ice cream shops.
- Coffee shops.

## 3.2. User profiles

### Owner or administrator

Responsible for configuring and administering the store.

Main activities:
- Configure the company and the store.
- Manage users and permissions.
- Register products and categories.
- Consult orders and customers.
- Configure payments and store operation.

### Store operator

Responsible for day-to-day operation.

Main activities:
- View new orders.
- Confirm or reject orders.
- Update order statuses.
- Consult customer information.
- Record payments when applicable.

### End customer

Person who accesses the public store to place an order.

Main activities:
- View products.
- Select products and add-ons.
- Enter the delivery address.
- Choose the payment method.
- Complete the order.
- Track the progress of the order.

---

# 4. Product scope

## 4.1. MVP scope

The MVP must cover the following modules:

1. Identity and authentication.
2. Company management and multi-tenancy.
3. Store management.
4. Product catalog.
5. Categories and option groups.
6. Public store (storefront).
7. Cart and checkout.
8. Order management.
9. Payment management.
10. Customer management.
11. Delivery status management.
12. Public order tracking.

## 4.2. Out of scope for the MVP

The following features are not part of the first version:

- Courier registration and management.
- Courier app.
- Assignment of orders to couriers.
- GPS tracking.
- Route optimization.
- Fleet management.
- Integration with marketplaces, such as iFood.
- Advanced inventory management.
- Issuance of invoices.
- Loyalty program.
- Advanced coupons and promotional campaigns.
- Advanced financial reports.
- Multiple stores per company in the initial commercial interface.

**Note on deliveries:** the platform will allow the store to manually update the progress of the delivery. Logistics will be organized by the establishment itself, outside the platform.

---

# 5. Organizational structure and multi-tenancy

## 5.1. Concepts

The platform must separate three concepts:

**User:** person who has credentials to access the platform.

**Company (Tenant):** organization responsible for a commercial operation within the platform.

**Store:** commercial establishment belonging to a company.

This separation is important to allow a company to have multiple stores in the future without requiring a significant structural change.

## 5.2. Requirements

- A user will be able to create a company.
- A user will be able to be associated with one or more companies, according to their permissions.
- A company will be able to have one or more stores in the data model.
- In the commercial MVP, each company will have only one active store.
- A company's data must be isolated from the data of other companies.
- Users will only be able to access resources of the companies they are associated with.
- Permissions must be controlled per company.

## 5.3. Access roles

The platform must support, initially:

- Owner.
- Administrator.
- Operator.

The specific permissions of each role will be defined in the functional specification for identity and tenancy.

---

# 6. Functional requirements

## 6.1. Identity and authentication

**RF-001:** The system must allow user sign-up.

**RF-002:** The system must allow authentication by credentials.

**RF-003:** The system must allow session termination.

**RF-004:** The system must allow password recovery.

**RF-005:** The system must allow the creation of companies.

**RF-006:** The system must allow the association of users with companies.

**RF-007:** The system must control access permissions according to the user's role.

**RF-008:** The system must prevent users from accessing data of companies they are not authorized to access.

## 6.2. Store management

**RF-009:** The system must allow configuring the store's data.

**RF-010:** The system must allow configuring name, description, visual identity and contact information.

**RF-011:** The system must allow configuring the store's address.

**RF-012:** The system must allow configuring opening hours.

**RF-013:** The system must allow activating or deactivating the store.

**RF-014:** The system must allow configuring order reception.

**RF-015:** The system must allow configuring delivery information and conditions.

**RF-016:** The system must allow configuring the delivery fee amount.

**RF-017:** The system must allow configuring regions or areas served by the store, according to the delivery rules defined by the establishment.

**RF-018:** The system must provide an exclusive public address for each store.

## 6.3. Categories and products

**RF-019:** The system must allow registering product categories.

**RF-020:** The system must allow editing and deleting categories.

**RF-021:** The system must allow defining the display order of categories.

**RF-022:** The system must allow registering products.

**RF-023:** The system must allow editing and deleting products.

**RF-024:** The system must allow configuring the name, description, price and image of products.

**RF-025:** The system must allow activating or deactivating products.

**RF-026:** The system must allow associating products with categories.

**RF-027:** The system must allow configuring product availability.

**RF-028:** The system must allow creating option groups and add-ons.

**RF-029:** The system must allow configuring required or optional options.

**RF-030:** The system must allow configuring the minimum and maximum number of selectable options.

**RF-031:** The system must allow defining additional prices for options.

**RF-032:** The system must allow associating option groups with products.

## 6.4. Public store

**RF-033:** The system must provide a public page for each store.

**RF-034:** The customer must be able to access the store without creating an account on the platform.

**RF-035:** The store must display the available categories and products.

**RF-036:** The store must display product images, descriptions and prices.

**RF-037:** The customer must be able to select products and their options.

**RF-038:** The customer must be able to add products to the cart.

**RF-039:** The customer must be able to change quantities and remove items from the cart.

**RF-040:** The system must display the order summary before completion.

**RF-041:** The system must inform when the store is closed or temporarily unavailable.

## 6.5. Cart and checkout

**RF-042:** The system must allow the customer to enter their contact details.

**RF-043:** The system must allow entering the delivery address.

**RF-044:** The system must allow entering a reference or note for the delivery.

**RF-045:** The system must calculate the subtotal of the products.

**RF-046:** The system must calculate the additional amounts of the products.

**RF-047:** The system must calculate the delivery fee according to the store's rules.

**RF-048:** The system must display the total amount before confirmation.

**RF-049:** The system must allow selecting an available payment method.

**RF-050:** The system must allow completing the order.

**RF-051:** The system must generate a public and secure identifier for tracking the order.

## 6.6. Order management

**RF-052:** The system must provide an order panel for the store.

**RF-053:** The system must display new orders received.

**RF-054:** The system must allow viewing the details of an order.

**RF-055:** The system must allow accepting or rejecting orders.

**RF-056:** The system must allow updating the preparation status.

**RF-057:** The system must allow updating the delivery status.

**RF-058:** The system must allow consulting the order history.

**RF-059:** The system must allow filtering orders by status and period.

**RF-060:** The system must keep the history of status changes.

**RF-061:** The system must allow recording operational notes related to the order.

## 6.7. Payment management

**RF-062:** The system must allow configuring the payment methods accepted by the store.

**RF-063:** The system must allow online payments.

**RF-064:** The system must allow payments made upon delivery.

**RF-065:** The system must record the payment method chosen.

**RF-066:** The system must record the payment status.

**RF-067:** The system must allow recording the confirmation of payments made upon delivery.

**RF-068:** The system must integrate with an online payment provider.

**RF-069:** The system must process payment notifications from the provider.

**RF-070:** The system must allow consulting the history of payments related to an order.

## 6.8. Customer management

**RF-071:** The system must register or update customer data from the orders placed.

**RF-072:** The system must allow consulting the store's customers.

**RF-073:** The system must allow viewing a customer's order history.

**RF-074:** The system must allow consulting the contact details and addresses provided by the customer.

## 6.9. Delivery management

**RF-075:** The system must allow the store to manually update the delivery status.

**RF-076:** The system must allow indicating when the order has left for delivery.

**RF-077:** The system must allow indicating when the order has been delivered.

**RF-078:** The system must allow recording a delivery failure.

**RF-079:** The system must allow recording notes related to the delivery.

**RF-080:** The system must make the updated status available for tracking by the customer.

The platform must not manage couriers or control their location.

## 6.10. Public tracking

**RF-081:** The system must provide a public page for tracking the order.

**RF-082:** The customer must be able to check the progress of the order using a secure link.

**RF-083:** The page must display the order number and its current status.

**RF-084:** The page must display relevant updates on the progress of the order.

**RF-085:** The system must prevent access to tracking from exposing sensitive customer data.

---

# 7. Business rules

## 7.1. Company and store

**RN-001:** Every store must belong to a company.

**RN-002:** Every data operation must respect isolation between companies.

**RN-003:** In the MVP, a company will be able to have only one active store in the commercial experience.

**RN-004:** The data model must allow multiple stores per company in the future.

**RN-005:** A store must have an exclusive public identifier, such as a slug.

## 7.2. Products and categories

**RN-006:** A product must belong to a store.

**RN-007:** A category must belong to a store.

**RN-008:** A product will only be able to be displayed in the public store when it is active and available.

**RN-009:** Unavailable products cannot be added to new orders.

**RN-010:** The selected options must respect the configured minimum and maximum quantities.

**RN-011:** The order price must be calculated based on the prices and options valid at the time of confirmation.

## 7.3. Orders

**RN-012:** Every order must belong to a store.

**RN-013:** Every order must have a unique identifier.

**RN-014:** The order must store a copy of the relevant data of the products, prices and options at the time of purchase.

**RN-015:** Later changes to the catalog must not modify orders already placed.

**RN-016:** An order must have a history of status changes.

**RN-017:** A rejected or canceled order cannot advance to later preparation or delivery stages.

**RN-018:** The store must be able to identify new orders and in-progress orders.

**RN-019:** The system must prevent the creation of duplicate orders resulting from resubmission of the same checkout request.

## 7.4. Payments

**RN-020:** An order must have a selected payment method.

**RN-021:** An online payment must be confirmed by the payment provider or by a trusted source of confirmation.

**RN-022:** Payment confirmation must be idempotent.

**RN-023:** Payments made upon delivery must remain pending until the store records their confirmation.

**RN-024:** The order and the payment must have independent but related states.

**RN-025:** The system must not consider an online payment confirmed merely because the customer returned to the provider's success page.

## 7.5. Delivery

**RN-026:** The store will be responsible for organizing and executing the delivery.

**RN-027:** The platform will only record the operational states reported by the store.

**RN-028:** An order will only be able to be marked as delivered after having been dispatched for delivery, respecting the allowed status transitions.

**RN-029:** Delivery failures must be recorded in the order history.

## 7.6. Security and privacy

**RN-030:** Users cannot consult data of other companies without authorization.

**RN-031:** The tracking link must use an unpredictable token.

**RN-032:** Customers' personal information must be protected.

**RN-033:** The system must follow the applicable principles of the LGPD.

**RN-034:** Passwords cannot be stored in plain text.

**RN-035:** Relevant administrative operations must be traceable.

---

# 8. Main flows

## 8.1. Sign-up and store configuration

1. User accesses the platform.
2. Signs up.
3. Creates a company.
4. Configures their store.
5. Registers categories.
6. Registers products and add-ons.
7. Configures payments and delivery conditions.
8. Publishes the store.
9. Shares the link with their customers.

## 8.2. Placing an order

1. Customer accesses the store's public link.
2. Browses the categories.
3. Selects products.
4. Configures options and add-ons.
5. Adds products to the cart.
6. Enters their details and address.
7. Selects the payment method.
8. Reviews the summary.
9. Confirms the order.
10. Receives a link to track the order.

## 8.3. Order processing by the store

1. Store receives a new order.
2. Operator views the details.
3. Order is accepted or rejected.
4. If accepted, it moves into preparation.
5. Store updates the status according to the operation.
6. When it is ready, the store records that it has left for delivery.
7. After delivery, the store marks the order as delivered.
8. Customer tracks the updates through the public link.

---

# 9. Order states and lifecycle

States must be defined explicitly and controlled by valid transitions.

Proposed initial states:

| State | Description |
|---|---|
| Awaiting confirmation | Order received and awaiting the store's decision |
| Confirmed | Order accepted by the store |
| In preparation | Store is preparing the order |
| Ready | Order is ready to leave |
| Out for delivery | Order is being delivered |
| Delivered | Order was delivered to the customer |
| Rejected | Order was not accepted by the store |
| Canceled | Order was canceled |
| Delivery failed | It was not possible to complete the delivery |

The allowed transitions, cancellation rules and exception handling will be detailed in the functional specification for order management.

---

# 10. Non-functional requirements

## 10.1. Security

- Mandatory authentication and authorization in the administrative areas.
- Data isolation per company.
- Protection against improper access to resources of other companies.
- Passwords stored with an appropriate hashing algorithm.
- Input validation.
- Protection against common attacks on web applications.
- Permission-based access control.
- Protection of public endpoints against abuse.

## 10.2. Performance

- The public store must load quickly on mobile devices.
- Catalog queries must be efficient.
- The panel must display recent orders without requiring constant manual reloading.
- Critical operations must avoid unnecessary database queries.

Latency and volume targets will be defined after MVP validation.

## 10.3. Availability and reliability

- The system must preserve the integrity of orders.
- Critical operations must be transactional when necessary.
- External integrations must have failure handling.
- Webhooks must support safe reprocessing.
- The system must record relevant operational errors.

## 10.4. Scalability

- The architecture must support growth in the number of companies and stores.
- The multi-tenant model must avoid dependence on a single company.
- The application must allow incremental evolution of the modules.
- The architecture must allow multiple stores per company in the future.

## 10.5. Usability

- Simple and responsive admin interface.
- Public store optimized for mobile devices.
- Purchase flow with few steps.
- Order states presented clearly.
- Understandable error messages.

## 10.6. Privacy and LGPD

- Collect only the data necessary for the operation.
- Protect personal and address data.
- Restrict access to customer information.
- Define data retention and deletion policies.
- Allow fulfillment of data subjects' rights as applicable.

---

# 11. Reference technical architecture

The detailed technical architecture will be defined in the feature implementation plans. As initial guidance, the following is recommended:

## 11.1. Backend

- Language: Go.
- Architecture: modular monolith.
- API: REST.
- Database: PostgreSQL.
- Data access: SQLC.
- Migrations: migrations tool.
- Real-time communication: Server-Sent Events (SSE), when applicable.
- API documentation: OpenAPI.

## 11.2. Frontend

- React.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.

The application must have two main experiences:

- Store admin panel.
- Public store for customers.

## 11.3. Infrastructure

- Docker for development and runtime environment.
- PostgreSQL as the main database.
- Image storage in an S3-compatible service.
- External provider for online payments.
- Structured logs.
- Error and availability monitoring.

Redis and other infrastructure components must be added only when there is a concrete need.

## 11.4. Architectural organization

The backend must be organized into domain modules, keeping responsibilities separate.

Planned modules:

- Identity.
- Tenancy.
- Store.
- Catalog.
- Customer.
- Cart.
- Order.
- Payment.
- Delivery.
- Storefront.

The Delivery module will be responsible only for delivery information and status updates. It must not contain entities or features for courier management.

---

# 12. Development strategy

The product must be developed incrementally, using independent functional specifications.

Suggested initial order:

| Order | Spec | Goal |
|---|---|---|
| 001 | Identity & Tenancy | Users, authentication, companies and isolation |
| 002 | Store Management | Store configuration and management |
| 003 | Product Catalog | Categories, products and add-ons |
| 004 | Storefront | Store public page |
| 005 | Cart & Checkout | Cart and order completion |
| 006 | Order Management | Order reception and management |
| 007 | Payment Integration | Online and on-delivery payments |
| 008 | Delivery Management | Manual updating of delivery statuses |
| 009 | Customer Tracking | Public order tracking |

The sequence may be adjusted according to dependencies identified during planning.

Each feature must go through:

1. Functional specification.
2. Requirements clarification.
3. Review and approval.
4. Technical planning.
5. Task generation.
6. Consistency analysis.
7. Implementation.
8. Testing and validation.

---

# 13. MVP acceptance criteria

The MVP will be considered functional when:

- A user is able to create an account.
- A user is able to create and administer a company.
- The data of different companies is isolated.
- A company is able to configure its store.
- The store is able to register categories and products.
- The store is able to configure add-ons and options.
- The store is able to publish its sales link.
- A customer is able to access the store without signing up.
- A customer is able to build a cart and complete an order.
- The system is able to record orders without duplication caused by resubmission of the same operation.
- The store is able to view and manage orders.
- The system is able to record online and on-delivery payments.
- The store is able to manually update the progress of the delivery.
- The customer is able to track their order through a secure link.
- The system preserves the history of orders and their changes.
- The experience works properly on mobile devices.

---

# 14. Assumptions and pending decisions

The following assumptions guide the initial development:

| Topic | Current decision |
|---|---|
| Segment | Food service |
| Delivery model | Establishment's own delivery |
| Courier management | Out of scope |
| Payments | Online and on delivery |
| Stores per company | One in the MVP; architecture prepared for multiple |
| Architecture | Modular monolith |
| Backend | Go |
| Frontend | React + TypeScript |
| Database | PostgreSQL |
| Interface | shadcn/ui + Tailwind |

Decisions that still need to be detailed in the respective specs:

- Online payment provider.
- Specific payment methods accepted.
- Delivery fee calculation rules.
- Configuration of neighborhoods, regions or service radius.
- Cancellation and refund policy.
- Operating rules and order scheduling.
- Data retention policy.
- SaaS plans, billing and subscription model.
- Per-plan limit rules.

These points must not be treated as already-approved requirements until they are defined.

---

# 15. Product principles

1. **Operational simplicity:** the system must make establishments' routine easier.
2. **Mobile first:** the customer experience must prioritize mobile devices.
3. **Secure by default:** isolation between companies must be guaranteed from the start.
4. **Data consistency:** orders and payments must maintain a reliable history.
5. **Incremental evolution:** new features must be incorporated without unnecessary architectural complexity.
6. **Operational independence:** the establishment must control its own sales and delivery operation.
7. **Low operating cost:** prioritize simple and efficient solutions during the MVP.

---

**End of document.**
