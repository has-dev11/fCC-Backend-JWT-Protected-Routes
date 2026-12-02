# JWT Protected Routes API

A backend REST API built as part of the **freeCodeCamp Back End Development and APIs** curriculum, demonstrating stateless authentication and route protection using **JSON Web Tokens (JWT)**.

## Overview

This project covers core authentication and authorization patterns in backend development, including issuing signed tokens upon login or registration, verifying incoming tokens via middleware, and restricting access to protected endpoints while rejecting unauthenticated or invalid requests.

## Key Features

* **Token Issuance:** Generates signed JWTs for authenticated requests or user sessions.
* **Authentication Middleware:** Verifies token validity and expiration before granting access to protected routes.
* **Protected Endpoints:** Restricts sensitive or private routes to requests carrying a valid `Authorization` header.
* **Error Handling:** Returns clear HTTP status codes (such as `401 Unauthorized` or `403 Forbidden`) for missing, malformed, or expired tokens.

## Tech Stack

* **Node.js** & **Express** — Server runtime, routing, and middleware pipeline.
* **JSON Web Tokens (JWT)** — Token-based authentication and verification.
* **REST API / JSON** — Request and response data format.
* **Git & GitHub** — Version control and repository hosting.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/has-dev11/fCC-Backend-JWT-Protected-Routes.git](https://github.com/has-dev11/fCC-Backend-JWT-Protected-Routes.git)
   cd fCC-Backend-JWT-Protected-Routes
