# Ultriti Cart - Public REST API Directory

This document details the public API surface for the **Ultriti Cart** system. It describes the integration interface for clients, showcasing catalog queries, high-level session endpoints, and general cart management behaviors.

---

## 1. Interface & Connectivity Guide

To facilitate client development, the frontend connects to the backend REST API via standard HTTPS payloads.
*   **Base URL (Local):** `http://localhost:3000`
*   **Base URL (Production):** Secured behind HTTPS reverse-proxies.
*   **Session Management:** Handled automatically via JSON Web Tokens (JWT) stored in secure, `httpOnly` client cookies.

---

## 2. Public Storefront & Catalog API (`/api/app/*`)

These endpoints are open to all users and anonymous clients to fetch application listings.

### 2.1 Get All Store Applications
*   **Method:** `GET`
*   **Endpoint:** `/api/app/getAllApps`
*   **Authentication:** Public (No Token Required)
*   **Description:** Returns all verified application listings.
*   **Response (JSON Example):**
    ```json
    {
      "message": "Apps fetched successfully",
      "success": true,
      "allApps": [
        {
          "_id": "686f2ff3df1c0b219a3b2422",
          "name": "Communichat",
          "price": 0,
          "platform": ["Windows", "webApp"],
          "imageUrl": "/images/communichat_interface.webp"
        }
      ]
    }
    ```

### 2.2 Get Single Application Details
*   **Method:** `GET`
*   **Endpoint:** `/api/app/getAppDetails/:appId`
*   **Authentication:** Public (No Token Required)
*   **Description:** Retrieves technical specifications, platform availability, pricing, and publisher data for a single product.
*   **Response (JSON Example):**
    ```json
    {
      "message": "got application details",
      "success": true,
      "appDetail": {
        "name": "Communichat",
        "description": "Instant messaging workspace tool.",
        "price": 0,
        "publisher": "ultriti",
        "platform": ["Windows", "webApp"]
      }
    }
    ```

---

## 3. High-Level Session & Profile API (`/api/user/*`)

Enables login tracking, support ticket submission, and user configuration updates.

### 3.1 Request Registration Verification Code
*   **Method:** `POST`
*   **Endpoint:** `/api/user/RegisteremailVerification`
*   **Authentication:** Public
*   **Description:** Requests a temporary 6-digit signup confirmation code.
*   **Request Payload (JSON Example):**
    ```json
    {
      "email": "user@example.com",
      "firstName": "John"
    }
    ```
*   **Response (JSON Example):**
    ```json
    {
      "message": "Email code sent successfully",
      "success": true
    }
    ```

### 3.2 User Authentication (Login)
*   **Method:** `POST`
*   **Endpoint:** `/api/user/login`
*   **Authentication:** Public
*   **Description:** Verifies credentials, records login telemetry, and issues a session cookie.
*   **Request Payload (JSON Example):**
    ```json
    {
      "email": "user@example.com",
      "password": "SecurePassword123",
      "deviceInfo": {
        "OS": "Windows",
        "BrowserName": "Chrome"
      }
    }
    ```
*   **Response (JSON Example):**
    ```json
    {
      "message": "User logged in successfully",
      "success": true,
      "userDetails": {
        "username": "johndoe",
        "email": "user@example.com",
        "country": "India"
      }
    }
    ```

### 3.3 User Session Logout
*   **Method:** `POST`
*   **Endpoint:** `/api/user/logout`
*   **Authentication:** Authenticated (Requires Token Cookie)
*   **Description:** Clears the client-side session token cookie.
*   **Response (JSON Example):**
    ```json
    {
      "message": "User logged out successfully",
      "success": true
    }
    ```

### 3.4 Read User Profile Details
*   **Method:** `GET`
*   **Endpoint:** `/api/user/user_profile/:id`
*   **Authentication:** Authenticated (Requires Token Cookie)
*   **Description:** Retrieves high-level profile parameters matching the active session.
*   **Response (JSON Example):**
    ```json
    {
      "message": "found user",
      "userDetail": {
        "username": "johndoe",
        "email": "user@example.com",
        "country": "India",
        "fullName": { "firstName": "John", "lastName": "Doe" }
      },
      "success": true
    }
    ```

### 3.5 Submit Help & Contact Form
*   **Method:** `POST`
*   **Endpoint:** `/api/user/GetEmailByUser/:id`
*   **Authentication:** Authenticated (Requires Token Cookie)
*   **Description:** Submits customer feedback to administrative dashboards. Implements a 24-hour rate limit checks.
*   **Request Payload (JSON Example):**
    ```json
    {
      "subject": "Platform Inquiry",
      "message": "Hello, I would like to inquire about publishing permissions."
    }
    ```
*   **Response (JSON Example):**
    ```json
    {
      "success": true,
      "message": "Message sent successfully!"
    }
    ```

---

## 4. Shopping Cart & Wishlist API (`/api/user/*` & `/api/app/*`)

Enables client-side synchronization of selected applications.

### 4.1 Fetch Cart Items Info
*   **Method:** `GET`
*   **Endpoint:** `/api/app/getCart/:userId`
*   **Authentication:** Public
*   **Description:** Resolves app identifiers within the user's cart list and returns detailed information.
*   **Response (JSON Example):**
    ```json
    {
      "message": "fetched cart Apps",
      "success": true,
      "cartApps": [
        {
          "_id": "686f2ff3df1c0b219a3b2422",
          "name": "Communichat",
          "price": 0
        }
      ]
    }
    ```

### 4.2 Add App to Cart
*   **Method:** `PUT`
*   **Endpoint:** `/api/user/addToCart/:id`
*   **Authentication:** Authenticated (Requires Token Cookie)
*   **Description:** Appends the application matching the ID parameter to the user's cart.
*   **Request Payload (JSON Example):**
    ```json
    {
      "_id": "686f2ff3df1c0b219a3b2422"
    }
    ```
*   **Response (JSON Example):**
    ```json
    {
      "message": "App added to cart successfully",
      "success": true
    }
    ```

### 4.3 Remove App from Cart
*   **Method:** `POST`
*   **Endpoint:** `/api/user/remveFromCart/:id`
*   **Authentication:** Authenticated (Requires Token Cookie)
*   **Description:** Removes the application matching the ID parameter from the user's cart.
*   **Response (JSON Example):**
    ```json
    {
      "message": "app removed from cart",
      "success": true
    }
    ```

### 4.4 Add App to Wishlist
*   **Method:** `PUT`
*   **Endpoint:** `/api/user/addToWishlist/:id`
*   **Authentication:** Authenticated (Requires Token Cookie)
*   **Description:** Appends the application matching the ID parameter to the user's wishlist.
*   **Request Payload (JSON Example):**
    ```json
    {
      "_id": "686f2ff3df1c0b219a3b2422"
    }
    ```
*   **Response (JSON Example):**
    ```json
    {
      "message": "App added to wishlist successfully",
      "success": true
    }
    ```

---

> [!WARNING]
> To protect proprietary application licensing models and security settings, additional routes (such as administrative operations, two-factor code confirmations, and password resets) are not fully exposed in this public directory. If you need further routes info or page info, contact the author of this repository.
