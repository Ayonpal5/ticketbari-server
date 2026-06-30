# TicketBari - Backend API Server

This repository contains the Node/Express API server for the TicketBari application.

## Tech Stack
- **Framework:** Node.js + Express
- **Database:** MongoDB + Mongoose
- **Authentication:** Better-Auth + JWT Middleware
- **Payments:** Stripe SDK
- **Security:** Helmet, CORS

## Getting Started

### 1. Prerequisites
Ensure you have [Node.js](https://nodejs.org/) installed (v18+ recommended) and a running instance of MongoDB (locally or via MongoDB Atlas).

### 2. Install Dependencies
Run the following command in the project root:
```bash
npm install
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory and configure the variables based on `.env.example`:
```env
PORT=5000
CLIENT_URL=http://127.0.0.1:5173
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
BETTER_AUTH_SECRET=your_better_auth_secret
BETTER_AUTH_URL=http://localhost:5000
BETTER_AUTH_DB=ticketbari
STRIPE_SECRET_KEY=your_stripe_secret_key
IMGBB_API_KEY=your_imgbb_api_key
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

- Set `CLIENT_URL` to your frontend local domain (`http://127.0.0.1:5173` or a comma-separated list of allowed domains in production).
- Set `BETTER_AUTH_URL` to this backend server URL (`http://localhost:5000`).

### 4. Database Seeding (Optional)
To seed the database with initial tickets, admin/vendor/user demo accounts, run:
```bash
npm run seed
```

### 5. Start Development Server
Start the development server with automatic reloading (via nodemon):
```bash
npm run dev
```
The server will start listening at `http://localhost:5000`.

---

## Deployment on Render

1. **Sign In/Sign Up:** Go to [Render](https://render.com/) and connect your GitHub account.
2. **Create Web Service:** Click **New +** > **Web Service**. Select your `ticketbari-server` repository.
3. **Build & Start Settings:**
   - **Environment:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
4. **Environment Variables:**
   - Add all environment variables from `.env.example`.
   - Ensure `CLIENT_URL` is set to your deployed Netlify frontend URL.
   - Ensure `BETTER_AUTH_URL` is set to the Render app URL (e.g., `https://your-service-name.onrender.com`).
   - Set `MONGODB_URI` to your MongoDB Atlas database connection string.
