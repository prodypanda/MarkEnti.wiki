

## MarkEnti API Documentation
Welcome to the MarkEnti wiki!
This document contains the API documentation for the MarkEnti application, built with Node.js and Express.js. It provides details about various API endpoints, data models, and authentication mechanisms.

### Table of Contents

- [API Endpoints](#api-endpoints)
- [Auth](#auth)
- [Users](#users)
- [Roles](#roles)
- [Permissions](#permissions)
- [Categories](#categories)
- [Products](#products)
- [Orders](#orders)
- [Payments](#payments)
- [Analytics](#analytics)
- [Design](#design)
- [Shipping](#shipping)
- [Promo Codes](#promo-codes)
- [Inventory](#inventory)
- [Discounts](#discounts)
- [Sales Reports](#sales-reports)
- [CMS](#cms)
- [Menus](#menus)
- [Guest Cart](#guest-cart)
- [Data Models](#data-models)
- [User](#user)
- [Role](#role)
- [Permission](#permission)
- [Category](#category)
- [Product](#product)
- [Order](#order)
- [CartItem](#cartitem)
- [GuestCartItem](#guestcartitem)
- [GuestCart](#guestcart)
- [Menu](#menu)
- [MenuItem](#menuitem)
- [ShippingConfig](#shippingconfig)
- [PromoCode](#promocode)
- [Discount](#discount)
- [PaymentFailure](#paymentfailure)
- [DesignConfig](#designconfig)
- [Authentication](#authentication)
- [JWT Authentication](#jwt-authentication)
- [Middlewares](#middlewares)
- [Logger Middleware](#logger-middleware)
- [Rate Limiting Middleware](#rate-limiting-middleware)
- [Sanitize Middleware](#sanitize-middleware)
- [CSRF Protection](#csrf-protection)
- [Guest Session Middleware](#guest-session-middleware)
- [HTTPS Middleware](#https-middleware)
- [Order Event Middleware](#order-event-middleware)
- [Category Sorting Middleware](#category-sorting-middleware)
- [Multer Middleware](#multer-middleware)
- [Validation Middleware](#validation-middleware)
- [Helpers](#helpers)
- [Slugify](#slugify)
- [Product Utils](#product-utils)
- [Validate Nesting Level](#validate-nesting-level)
- [Delete Entity](#delete-entity)
- [Retrieve Entity Tree](#retrieve-entity-tree)
- [Configuration](#configuration)
- [MongoDB Connection](#mongodb-connection)
- [Passport Configuration](#passport-configuration)
- [PayPal Configuration](#paypal-configuration)
- [Stripe Configuration](#stripe-configuration)
- [Email Service](#email-service)
- [Discount Scheduler](#discount-scheduler)

---

### API Endpoints

#### Auth

- `POST /api/auth/register`: Registers a new user.
- `POST /api/auth/login`: Authenticates a user and returns a JWT token.

#### Users

- `GET /api/users`: Retrieves all users (requires authentication).
- `GET /api/users/profile`: Retrieves the authenticated user's profile.
- `GET /api/users/{id}`: Retrieves a user by ID (requires authentication).
- `PUT /api/users/profile/{id}`: Updates a user's profile (requires authentication and admin or owner role).
- `DELETE /api/users/{id}`: Deletes a user (requires authentication and admin or owner role).

#### Roles

- `GET /api/roles`: Retrieves all roles (requires authentication).
- `GET /api/roles/{id}`: Retrieves a role by ID (requires authentication).
- `POST /api/roles`: Creates a new role (requires authentication).
- `PUT /api/roles/{id}`: Updates a role by ID (requires authentication).
- `DELETE /api/roles/{id}`: Deletes a role by ID (requires authentication).

#### Permissions

- `GET /api/permissions`: Retrieves all permissions (requires authentication).
- `GET /api/permissions/{id}`: Retrieves a permission by ID (requires authentication).
- `POST /api/permissions`: Creates a new permission (requires authentication).
- `PUT /api/permissions/{id}`: Updates a permission (requires authentication).
- `DELETE /api/permissions/{id}`: Deletes a permission (requires authentication).

#### Categories

- `POST /api/categories`: Creates a category (requires authentication).
- `PUT /api/categories/{id}`: Updates a category (requires authentication).
- `DELETE /api/categories/{id}`: Deletes a category (requires authentication).
- `GET /api/categories`: Retrieves a list of categories.
- `GET /api/categories/{id}`: Retrieves a specific category by ID (requires authentication).

#### Products

- `POST /api/products`: Creates a new product.
- `PUT /api/products/{id}`: Updates an existing product by ID.
- `DELETE /api/products/{id}`: Deletes a product by ID.
- `GET /api/products/{idOrSlug}`: Retrieves a product by ID or slug.
- `GET /api/products`: Retrieves all products.

#### Orders

- `POST /api/orders`: Places a new order (requires authentication).
- `PUT /api/orders/{id}/status`: Updates an order's status (requires authentication).
- `PUT /api/orders/{id}/cancel`: Cancels an order (requires authentication).
- `PUT /api/orders/{id}/refund`: Refunds an order (requires authentication).
- `GET /api/orders`: Retrieves all orders (requires authentication).
- `GET /api/orders/{id}`: Retrieves an order by ID (requires authentication).
- `GET /api/orders/customer/{customerId}`: Retrieves orders for a specific customer (requires authentication).

#### Payments

- `POST /api/payments/process-paypal-payment`: Processes a PayPal payment (requires authentication).
- `POST /api/payments/process-stripe-payment`: Processes a Stripe payment (requires authentication).

#### Analytics

- `GET /api/analytics/registration`: Retrieves registration statistics (requires authentication).
- `GET /api/analytics/sales`: Retrieves sales statistics (requires authentication).
- `GET /api/analytics/payment-failures`: Retrieves payment failure analytics (requires authentication).

#### Design

- `POST /api/design/config`: Creates a design configuration (requires authentication and admin or owner role).
- `GET /api/design/config/{id}`: Retrieves a design configuration (requires authentication and admin or owner role).
- `PUT /api/design/config/{id}`: Updates a design configuration (requires authentication and admin or owner role).

#### Shipping

- `GET /api/shipping`: Retrieves available shipping options (requires authentication).
- `POST /api/shipping`: Creates a new shipping option (requires authentication).
- `PUT /api/shipping/{id}`: Updates a shipping option (requires authentication).
- `DELETE /api/shipping/{id}`: Deletes a shipping option (requires authentication).

#### Promo Codes

- `POST /api/promocodes`: Creates a new promo code (requires authentication).
- `GET /api/promocodes`: Retrieves all promo codes (requires authentication).
- `GET /api/promocodes/{code}`: Retrieves a promo code by code (requires authentication).
- `PUT /api/promocodes/{code}`: Updates a promo code (requires authentication).
- `DELETE /api/promocodes/{code}`: Deletes a promo code (requires authentication).

#### Inventory

- `PUT /api/inventory/{id}`: Updates the inventory count for a product (requires authentication).
- `GET /api/inventory/{id}`: Retrieves the inventory count for a product (requires authentication).

#### Discounts

- `POST /api/discounts`: Creates a new discount (requires authentication).
- `PUT /api/discounts/{id}`: Updates a discount (requires authentication).

#### Sales Reports

- `GET /api/sales-reports/report`: Retrieves a sales report for a given date range (requires authentication).

#### CMS

- `POST /api/cms/pages`: Creates a new page (requires authentication).
- `PUT /api/cms/pages/{id}`: Updates a page (requires authentication).
- `DELETE /api/cms/pages/{id}`: Deletes a page (requires authentication).
- `GET /api/cms/pages/{id}`: Retrieves a page by ID (requires authentication).
- `GET /api/cms/pages`: Retrieves all pages (requires authentication).

#### Menus

- `POST /api/menus`: Creates a new menu (requires authentication).
- `PUT /api/menus/{id}`: Updates a menu (requires authentication).
- `DELETE /api/menus/{id}`: Deletes a menu (requires authentication).
- `GET /api/menus`: Retrieves all menus (requires authentication).
- `GET /api/menus/{id}`: Retrieves a menu by ID (requires authentication).

#### Menu Items

- `POST /api/menus/items`: Creates a new menu item (requires authentication).
- `PUT /api/menus/items/{id}`: Updates a menu item (requires authentication).
- `DELETE /api/menus/items/{id}`: Deletes a menu item (requires authentication).
- `GET /api/menus/items`: Retrieves all menu items (requires authentication).
- `GET /api/menus/items/{id}`: Retrieves a menu item by ID (requires authentication).
- `POST /api/menus/items/reorder`: Reorders menu items (requires authentication).

#### Guest Cart

- `POST /api/carts/guest`: Creates a new guest cart.
- `POST /api/carts/guest/items`: Adds an item to the guest cart.
- `DELETE /api/carts/guest/items/{itemId}`: Removes an item from the guest cart.
- `GET /api/carts/guest`: Retrieves the current guest cart.

---

### Data Models

#### User

- `username`: String (required, unique)
- `email`: String (required, unique)
- `password`: String (required)
- `role`: String (enum: root, admin, manager, customer, guest, default: customer)
- `roles`: Array of Role object IDs

#### Role

- `name`: String (required, unique)
- `permissions`: Array of Permission object IDs

#### Permission

- `name`: String (required, unique)
- `description`: String (optional)

#### Category

- `name`: String (required, unique)
- `description`: String (required)
- `parent`: ObjectId of parent category (default: null)
- `ancestors`: Array of ObjectIds of ancestor categories
- `isActive`: Boolean (default: true)
- `sortOrder`: Integer (default: 0)
- `image`: String (URL)
- `icon`: String
- `seoTitle`: String
- `seoDescription`: String
- `slug`: String (slugified name for URLs)

#### Product

- `name`: String (required)
- `slug`: String (unique)
- `description`: String (required)
- `price`: Number (required)
- `images`: Array of strings (URLs)
- `category`: ObjectId reference to Category
- `variations`: Array of objects (color, size, stock, additionalPrice)
- `inventoryCount`: Number (required, minimum 0)

#### Order

- `customer`: ObjectId reference to User (required)
- `products`: Array of objects (product: ObjectId, quantity: integer) (required)
- `totalAmount`: Number (required)
- `status`: String (enum: pending, processing, shipped, delivered, cancelled, refunded, payment_failed, default: pending)
- `failureReason`: String
- `preferences`: Array of strings

#### CartItem

- `product`: ObjectId reference to Product (required)
- `quantity`: Integer (required, minimum 1)
- `price`: Number (required)

#### GuestCartItem

- `product`: ObjectId reference to Product (required)
- `quantity`: Integer (required, minimum 1)
- `price`: Number (required)

#### GuestCart

- `sessionId`: String (required)
- `items`: Array of GuestCartItem objects

#### Menu

- `title`: String (required, unique, minLength: 3, maxLength: 100)
- `slug`: String (required, unique, lowercase)
- `visible`: Boolean (default: true)
- `items`: Array of ObjectIds referencing MenuItem model

#### MenuItem

- `title`: String (required)
- `slug`: String (required, lowercase)
- `link`: String (required)
- `orderIndex`: Integer (required, default: 0)
- `istoplevel`: Boolean (required, default: false)
- `parent`: ObjectId reference to MenuItem (default: null)
- `ancestors`: Array of ObjectIds of ancestor MenuItems

#### ShippingConfig

- `type`: String (enum: flat_rate, vendor_paid, free, required)
- `cost`: Number (required if type is flat_rate)

#### PromoCode

- `code`: String (required, unique)
- `discountPercentage`: Number (required, minimum 0, maximum 100)
- `expirationDate`: Date
- `isEnabled`: Boolean (default: true)

#### Discount

- `productId`: ObjectId reference to Product (required)
- `discountPercentage`: Number (required, minimum 0, maximum 100)
- `startDate`: Date (required)
- `endDate`: Date (required)
- `isActive`: Boolean (default: false)
- `maxUsage`: Integer (minimum 0, 0 for unlimited)
- `usageCount`: Integer (minimum 0)

#### PaymentFailure

- `orderId`: ObjectId reference to Order (required)
- `reason`: String (required)
- `occurredAt`: Date

#### DesignConfig

- `user`: ObjectId reference to User (required)
- `theme`: String (default: 'default')
- `customCSS`: String
- `colors`: Object (primary, secondary, background, accent)
- `layout`: Object (headerPosition, menuPosition, sidebarPosition, roundedCorners)
- `logo`: Object (url, altText)
- `favicon`: String (URL)
- `backgroundImage`: String (URL)
- `socialMediaLinks`: Array of objects (platform, link, icon)
- `typography`: Object (fonts, baseFontSize, headingStyles)
- `breakpoints`: Object (xs, sm, md, lg, xl)
- `spacing`: Object (small, medium, large, extraLarge)
- `border`: Object (width, style, color)

---

### Authentication

#### JWT Authentication

The MarkEnti API uses JWT (JSON Web Token) for authentication. When a user logs in successfully, a JWT token is issued and should be included in the `Authorization` header of subsequent requests to protected API endpoints.

---

### Middlewares

#### Logger Middleware

Logs request and response information to the console for debugging purposes.

#### Rate Limiting Middleware

Limits the number of API requests per IP address within a specific time window to prevent abuse.

#### Sanitize Middleware

Sanitizes request data to prevent NoSQL query injection attacks.

#### CSRF Protection

Protects against Cross-Site Request Forgery (CSRF) attacks.

#### Guest Session Middleware

Creates and manages guest sessions for users who are not logged in.

#### HTTPS Middleware

Redirects HTTP requests to HTTPS for secure communication.

#### Order Event Middleware

Calculates user preferences based on completed orders.

#### Category Sorting Middleware

Applies sorting and filtering to category requests.

#### Multer Middleware

Handles file uploads, specifically for category images.

#### Validation Middleware

Validates user input for various API endpoints to ensure data integrity.

---

### Helpers

#### Slugify

Generates unique slugs for categories, products, and menu items.

#### Product Utils

Applies active discounts to products.

#### Validate Nesting Level

Ensures that categories and menu items do not exceed the maximum nesting depth.

#### Delete Entity

Deletes an entity and its descendants or cleans up references to it.

#### Retrieve Entity Tree

Recursively retrieves a tree of categories or menu items.

---

### Configuration

#### MongoDB Connection

Establishes a connection to the MongoDB database using the provided URI.

#### Passport Configuration

Configures Passport.js for local and JWT authentication strategies.

#### PayPal Configuration

Configures the PayPal API client with credentials and mode.

#### Stripe Configuration

Configures the Stripe API client with the secret key.

#### Email Service

Configures and sends emails using Nodemailer.

#### Discount Scheduler

Schedules a task to deactivate expired discounts periodically.



