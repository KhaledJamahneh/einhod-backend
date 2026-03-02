# Backend Repository Setup Instructions

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `einhod-backend`
3. Description: `Backend API for Einhod Water - Render Ready`
4. Public
5. Click "Create repository"

## Step 2: Push Backend Code

```bash
cd /home/eito_new/Downloads/einhod-backend

# Remove old remote if exists
git remote remove origin

# Add your new repo
git remote add origin https://github.com/KhaledJamahneh/einhod-backend.git

# Push
git push -u origin main
```

## Step 3: Deploy to Render

### A. Create PostgreSQL Database
1. Go to https://dashboard.render.com
2. Click "New +" → "PostgreSQL"
3. Name: `einhod-water-db`
4. Database: `einhod_water`
5. User: (auto-generated)
6. Region: Choose closest to you
7. Plan: Free
8. Click "Create Database"
9. **Copy the Internal Database URL** (looks like: `postgresql://user:pass@host/db`)

### B. Create Web Service
1. Click "New +" → "Web Service"
2. Connect your GitHub account
3. Select `einhod-backend` repository
4. Settings:
   - **Name:** `einhod-water-api`
   - **Region:** Same as database
   - **Branch:** `main`
   - **Root Directory:** (leave empty)
   - **Environment:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Plan:** Free

### C. Add Environment Variables
Click "Environment" tab and add:

```
NODE_ENV=production
PORT=3000
DB_HOST=<from-internal-url>
DB_PORT=5432
DB_NAME=einhod_water
DB_USER=<from-internal-url>
DB_PASSWORD=<from-internal-url>
JWT_SECRET=your-super-secret-jwt-key-min-32-chars-long
JWT_REFRESH_SECRET=your-other-secret-refresh-key-different
```

**To extract from Internal Database URL:**
`postgresql://USER:PASSWORD@HOST:PORT/DATABASE`

### D. Run Database Schema
1. In Render Dashboard, go to your PostgreSQL database
2. Click "Connect" → "External Connection"
3. Use any PostgreSQL client (pgAdmin, DBeaver, or psql):
   ```bash
   psql -h <external-host> -U <user> -d einhod_water
   ```
4. Copy and paste the entire content of `database/schema.sql`
5. Execute it

### E. Deploy
1. Click "Manual Deploy" → "Deploy latest commit"
2. Wait for build to complete (~2-3 minutes)
3. Your API will be live at: `https://einhod-water-api.onrender.com`

## Step 4: Test API

```bash
curl https://einhod-water-api.onrender.com/health
```

Should return:
```json
{
  "status": "ok",
  "timestamp": "...",
  "uptime": 123.45,
  "environment": "production"
}
```

Test login:
```bash
curl -X POST https://einhod-water-api.onrender.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"owner","password":"Admin123!"}'
```

## Step 5: Update Flutter App

In your Flutter app, update the API base URL:

**File:** `lib/core/network/dio_client.dart`

```dart
static const String baseUrl = 'https://einhod-water-api.onrender.com/api/v1';
```

Then rebuild your APK!

## Notes

- Free tier sleeps after 15 min of inactivity (first request takes ~30s to wake)
- Upgrade to paid plan ($7/month) for always-on service
- Database has 1GB storage on free tier
- Automatic HTTPS included
- Auto-deploys on git push

## Troubleshooting

**Build fails?**
- Check logs in Render dashboard
- Verify `package.json` has all dependencies

**Database connection fails?**
- Use Internal Database URL (not External)
- Verify environment variables are correct
- Check database is in same region

**API returns 500?**
- Check application logs in Render
- Verify database schema was run
- Check JWT secrets are set
