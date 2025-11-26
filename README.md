**Project**

- **Name:** `user-auth-api`
  - Simple Node.js + Express user authentication API using MongoDB, Mongoose, JWT and bcrypt.

**Overview**

- **Purpose:** Provides register/login and basic authenticated user profile operations (get, update, delete).
- **Stack:** `Node.js`, `Express`, `MongoDB` (via `mongoose`), `jsonwebtoken`, `bcryptjs`.

**Prerequisites**

- **Node.js:** v16+ recommended.
- **npm:** bundled with Node.js.
- **MongoDB:** a running MongoDB instance or Atlas connection string.

**Clone & Install**

- **Clone:**

  ```powershell
  git clone <repository-url>
  cd user-auth-api
  ```

- **Install dependencies:**

  ```powershell
  npm install
  ```

**Environment**

- Create a `.env` file in the project root (there is a sample in the repo). Required variables:

- **`PORT`**: Port the server listens on (example: `5000`).
- **`MONGO_URI`**: MongoDB connection string (Atlas or local URI).
- **`JWT_SECRET`**: Secret used to sign JWT tokens.
- **`JWT_EXPIRES_IN`**: Token expiry (example: `7d`).

Example `.env`:

```dotenv
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/mydb?retryWrites=true&w=majority
JWT_SECRET=supersecret123
JWT_EXPIRES_IN=7d
```

**Run**

- Start the server:

  ```powershell
  node server.js
  ```

- After successful MongoDB connection the console will show `MongoDB connected` and `Server running on port ...`.

**Project Structure**

- **`server.js`**: App entry — configures middleware, routes and connects to MongoDB.
- **`routes/authRoutes.js`**: Register and login endpoints.
- **`routes/userRoutes.js`**: Authenticated user profile endpoints (get/update/delete current user).
- **`models/User.js`**: Mongoose `User` model.
- **`middleware/auth.js`**: JWT authentication middleware.

**API Endpoints**

- Base URL: `http://localhost:<PORT>` (default `5000` when `PORT=5000`).

- **Register**: `POST /api/auth/register`
  - Body (JSON): `{ "name": "Your Name", "email": "you@example.com", "password": "secret" }`
  - Response: `{ user: { id, name, email }, token }`

- **Login**: `POST /api/auth/login`
  - Body (JSON): `{ "email": "you@example.com", "password": "secret" }`
  - Response: `{ user: { id, name, email }, token }`

- **Get current user**: `GET /api/users/me` (Authenticated)
  - Header: `Authorization: Bearer <token>`
  - Response: user object (without password)

- **Update current user**: `PUT /api/users/me` (Authenticated)
  - Header: `Authorization: Bearer <token>`
  - Body (any of): `{ "name": "New Name", "email": "new@example.com", "password": "newpassword" }`
  - Response: updated user object (without password)

- **Delete account**: `DELETE /api/users/me` (Authenticated)
  - Header: `Authorization: Bearer <token>`
  - Response: `{ message: "User account deleted successfully" }`

**Quick curl examples**

- Register (PowerShell / curl):

  ```powershell
  curl -X POST "http://localhost:5000/api/auth/register" -H "Content-Type: application/json" -d '{"name":"Alice","email":"alice@example.com","password":"password123"}'
  ```

- Login:

  ```powershell
  curl -X POST "http://localhost:5000/api/auth/login" -H "Content-Type: application/json" -d '{"email":"alice@example.com","password":"password123"}'
  ```

- Use returned token for authenticated requests (replace `<token>`):

  ```powershell
  curl -H "Authorization: Bearer <token>" "http://localhost:5000/api/users/me"
  ```

**Notes & Security**

- Passwords are hashed using `bcryptjs` before storage.
- JWT secret is read from environment — keep it safe and do not commit `.env` to source control.
- The example `.env` in the repo contains a placeholder Atlas URI — replace with your own credentials or a local MongoDB URI.

**Extending / Improvements**

- Add validation libraries (e.g., `express-validator`) for stronger request validation.
- Add logging and request rate limiting for production readiness.
- Add test scripts and CI integration.

**Testing**

- There are no automated tests included. You can exercise the API using `curl`, Postman, or an HTTP client.

**License**

- Open source — feel free to add a license file (e.g., `MIT`).
