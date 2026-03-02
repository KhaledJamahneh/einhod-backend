# Einhod Water Backend API

Backend API for Einhod Pure Water Delivery Management System.

## Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com)

### Quick Deploy Steps:

1. **Fork/Push this repo to GitHub**

2. **Create PostgreSQL Database on Render:**
   - Go to Render Dashboard
   - New → PostgreSQL
   - Name: `einhod-water-db`
   - Copy the Internal Database URL

3. **Create Web Service on Render:**
   - New → Web Service
   - Connect your GitHub repo
   - Settings:
     - **Name:** `einhod-water-api`
     - **Environment:** Node
     - **Build Command:** `npm install`
     - **Start Command:** `npm start`
     - **Plan:** Free

4. **Add Environment Variables:**
   ```
   NODE_ENV=production
   PORT=3000
   DB_HOST=<from-render-postgres>
   DB_PORT=5432
   DB_NAME=<from-render-postgres>
   DB_USER=<from-render-postgres>
   DB_PASSWORD=<from-render-postgres>
   JWT_SECRET=<generate-random-32-chars>
   JWT_REFRESH_SECRET=<generate-random-32-chars>
   ```

5. **Run Database Schema:**
   - Connect to your Render PostgreSQL
   - Run the SQL from `database/schema.sql`

## Local Development

```bash
npm install
cp .env.example .env
# Edit .env with your local database credentials
npm run dev
```

## API Endpoints

- `POST /api/v1/auth/login` - User login
- `GET /api/v1/auth/me` - Get current user
- `POST /api/v1/auth/logout` - Logout
- More endpoints in development...

## Tech Stack

- Node.js + Express
- PostgreSQL + PostGIS
- JWT Authentication
- bcrypt for passwords

## Default Credentials

- Username: `owner`
- Password: `Admin123!`

⚠️ Change immediately after first login!
