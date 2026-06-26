# Ultriti Cart - Public Frontend Showcase & Guide

This document provides a public-facing overview of the **Ultriti Cart** client-side application interface, detailing its UX design systems, state caching strategies, and page routing logic for non-technical users and reviewers.

---

## 1. UX Design & Aesthetic Framework

Ultriti Cart is built to deliver a premium storefront experience using a modern visual design system:
*   **Modern Glassmorphism styling:** Interface components leverage semi-transparent panels with background blur effects, thin border outlines, and drop shadows to establish high-end layouts.
*   **Aesthetic Color System:** Built on top of a dark slate palette to reduce eye fatigue and make colorful application logo banners pop.
*   **Responsive Frameworks:** All elements—including the catalog grids, user profile settings, and shopping checkouts—automatically adjust across mobile phones, tablets, and desktop displays.

---

## 2. Main Storefront Pages & Flows

The client interface is split into distinct functional workspaces:

### 2.1 Catalog Navigation Workspace
*   **Storefront Grid:** Displays available marketplace applications, highlighting pricing, discount promotions, and ratings.
*   **App Detail Frame:** Displays technical descriptions, compatible platform tags (such as webApp or Windows), reviews, pricing options, and launcher shortcuts.

### 2.2 Client Checkout & Wishlist Pipeline
*   **Shopping Cart View:** Displays selected application licenses and coordinates order checkouts.
*   **Wishlist Grid:** A dashboard for saving interest in apps for later purchase.

### 2.3 User Security & Profile Center
*   **Account Settings:** Form inputs to update display settings, profile graphics, and region details.
*   **Two-Factor Verification Panel:** Toggles optional multi-factor email verification pins to secure the user's account.
*   **Session Audit Logs:** Displays the user agent history (such as OS and browser type) of the last 5 successful logins.

### 2.4 Customer Help Desk
*   **Contact Form:** A protected interface to submit feedback or inquiries, secured by a 24-hour rate limit limit.

---

## 3. Client State & Cache Management (Abstract View)

The application handles interface actions smoothly using an in-memory client state caching engine:

```
                  ┌─────────────────────────────────────────┐
                  │          In-Memory Client State         │
                  └────────────────────┬────────────────────┘
                                       │
                      ┌────────────────┼────────────────┐
                      ▼                ▼                ▼
                [Session State]   [Cart Items]   [Wishlist Items]
                      │                │                │
                      └────────────────┼────────────────┘
                                       │
                  ┌────────────────────▼────────────────────┐
                  │    Persistent Storage Caching Engine    │
                  └─────────────────────────────────────────┘
```

*   **Persistent Caching:** State details—such as login status, items in the cart, and wishlist selections—are saved to local storage. This ensures that users do not lose their selections or session status when reloading the page.
*   **Automatic Synchronization:** When the client logs in, local state data is merged with the user's backend database records automatically.

---

## 4. Client Telemetry & Browser Logging

To safeguard user accounts from unauthorized access, the login component captures user agent metadata:
*   **Captured footprint parameters:** Browser Name (e.g. Chrome, Firefox, Safari), Browser Version, and Client Operating System (e.g. Windows, MacOS, iOS, Android).
*   **Integration:** These footprint metrics are sent to the backend during authentication to log and alert users of new logins.

---

## 5. Local Running Instructions

### 5.1 Prerequisites
*   Node.js runtime environment installed.

### 5.2 Commands
1.  Navigate into the client workspace folder.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Run the local development server:
    ```bash
    npm run dev
    ```

---

> [!WARNING]
> To protect database structure configuration, component files, contexts, and state slices, detailed client folder structures and source code are not fully exposed in this public directory. If you need further routes info or page info, contact the author of this repository.
