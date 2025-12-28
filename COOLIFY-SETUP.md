# Coolify Deployment - Step by Step

## Quick Reference
- **GitHub Repo**: https://github.com/hotlistai/hotlist-clients-crm
- **Domain**: clients.hotlistai.com
- **Coolify Server**: 72.62.130.146
- **Coolify Dashboard**: https://coolify.hotlistai.io

## Step 1: Create New Application in Coolify

1. Log in to Coolify at https://coolify.hotlistai.io
2. Go to your project (or create new one)
3. Click **"+ New Resource"** → **"Application"**
4. Choose **"Public Repository"**

## Step 2: Configure Git Repository

1. **Repository URL**: `https://github.com/hotlistai/hotlist-clients-crm`
2. **Branch**: `master`
3. **Build Pack**: Select **"Dockerfile"**
4. **Dockerfile Location**: `./Dockerfile` (default)
5. Click **"Continue"**

## Step 3: Set Application Name & Domain

1. **Application Name**: `hotlist-clients-crm`
2. **Domains**: Add `clients.hotlistai.com`
3. **Enable SSL**: ✅ Check "Generate SSL Certificate"
4. **Port**: `80` (internal port, Coolify will handle 443)

## Step 4: Configure Environment Variables

Click on **"Environment Variables"** and add the following:

### Required Variables (Update these!)

```bash
# Application
APP_NAME="HotList Clients"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://clients.hotlistai.com
APP_KEY=base64:8dQ7xw/kM9EYMV4cUkzKgET8jF4P0M0TOmmqN05RN2w=

# Database (Use Coolify PostgreSQL)
DB_CONNECTION=pgsql
DB_HOST=your-postgres-host-from-coolify
DB_PORT=5432
DB_DATABASE=hotlist_crm
DB_USERNAME=your-db-user
DB_PASSWORD=your-secure-password

# Redis (Use Coolify Redis)
CACHE_STORE=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
REDIS_HOST=your-redis-host-from-coolify
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password

# Session
SESSION_LIFETIME=9999
SESSION_DOMAIN=.hotlistai.com

# Mail (Update with your settings)
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="noreply@hotlistai.com"
MAIL_FROM_NAME="HotList Clients"

# Wave
WAVE_DEMO=false
WAVE_DOCS=false
WAVE_BAR=false

# Stripe (Get from Stripe Dashboard)
BILLING_PROVIDER=stripe
STRIPE_PUBLISHABLE_KEY=pk_live_your_key
STRIPE_SECRET_KEY=sk_live_your_key
STRIPE_WEBHOOK_SECRET=whsec_your_secret
```

## Step 5: Create Database & Redis (in Coolify)

### Create PostgreSQL Database:
1. In Coolify, go to **"Resources"** → **"+ New Resource"** → **"Database"**
2. Select **"PostgreSQL"**
3. Name: `hotlist-clients-db`
4. Create database
5. Copy the connection details to your environment variables above

### Create Redis:
1. Go to **"Resources"** → **"+ New Resource"** → **"Database"**
2. Select **"Redis"**
3. Name: `hotlist-clients-redis`
4. Create database
5. Copy the connection details to your environment variables above

## Step 6: DNS Configuration

Point your domain to Coolify server:

1. Go to your DNS provider (Cloudflare, GoDaddy, etc.)
2. Add an A record:
   ```
   Type: A
   Name: clients
   Value: 72.62.130.146
   TTL: Auto
   ```
3. Wait for DNS propagation (5-30 minutes)

## Step 7: Deploy!

1. Go back to your application in Coolify
2. Click **"Deploy"** button
3. Watch the build logs
4. Wait for deployment to complete (5-10 minutes)

## Step 8: Post-Deployment Setup

Once deployed, run these commands in **Coolify Terminal**:

### Access Terminal:
1. Go to your application
2. Click **"Terminal"** or **"Execute Command"**

### Run Migration:
```bash
php artisan migrate --force --seed
```

### Create Storage Link:
```bash
php artisan storage:link
```

### Create Admin User:
```bash
php artisan tinker
```
Then run:
```php
$user = App\Models\User::create([
    'name' => 'Admin',
    'email' => 'admin@hotlistai.com',
    'password' => bcrypt('YourSecurePassword123!'),
    'email_verified_at' => now(),
]);
$user->assignRole('admin');
exit
```

## Step 9: Configure Stripe Webhooks

1. Go to [Stripe Dashboard](https://dashboard.stripe.com)
2. Navigate to **Developers** → **Webhooks**
3. Click **"Add endpoint"**
4. Enter URL: `https://clients.hotlistai.com/webhook/stripe`
5. Select events:
   - `customer.subscription.created`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
   - `invoice.payment_succeeded`
   - `invoice.payment_failed`
6. Copy the webhook signing secret
7. Update `STRIPE_WEBHOOK_SECRET` in Coolify environment variables
8. Redeploy the application

## Step 10: Test Everything!

✅ Visit https://clients.hotlistai.com
✅ Visit https://clients.hotlistai.com/admin
✅ Login with admin credentials
✅ Create a test subscription plan
✅ Test client registration
✅ Test payment flow

## Troubleshooting

### Build Fails:
- Check build logs in Coolify
- Verify Dockerfile exists in repo
- Check GitHub repo is accessible

### 500 Error:
- Check application logs in Coolify
- Verify all environment variables are set
- Check database connection

### Can't Access Site:
- Verify DNS has propagated: `dig clients.hotlistai.com`
- Check SSL certificate generated successfully
- Verify port 80 and 443 are open

### Database Connection Failed:
- Verify database is running in Coolify
- Check DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD
- Ensure database and app are in same network

## Auto-Deploy from GitHub

To enable automatic deployment when you push to GitHub:

1. Go to application settings in Coolify
2. Enable **"Auto Deploy"**
3. Now every push to `master` branch will trigger a deployment

## Updating the Application

To update after making changes:

```bash
# On your local machine
cd "/Applications/Saas CRM"
# Make your changes...
git add .
git commit -m "Your changes"
git push origin master

# Coolify will auto-deploy if enabled
# Or manually click "Deploy" in Coolify dashboard
```

---

## 🎉 Your HotList Clients CRM is now live!

**Admin Panel**: https://clients.hotlistai.com/admin
**Client Portal**: https://clients.hotlistai.com
