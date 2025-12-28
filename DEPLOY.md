# HotList Digital CRM - Deployment Guide

## Overview
This is a Laravel Wave SaaS CRM application configured for deployment on Coolify with dual domain setup.

### Domains
- **Public Site**: hotlistdigital.com
- **CRM/Admin**: crm.hotlistai.com

## Prerequisites
- Coolify server with Docker support
- PostgreSQL database
- Redis instance
- Stripe account (for payments)

## Deployment Steps

### 1. Coolify Setup

1. **Create New Application in Coolify**
   - Go to your Coolify dashboard
   - Click "New Resource" > "Application"
   - Choose "Git Repository"
   - Add your Git repository URL

2. **Configure Build Pack**
   - Build Pack: Docker
   - Dockerfile Location: `./Dockerfile`

3. **Set Environment Variables**

Copy the following environment variables to Coolify:

```bash
APP_NAME="HotList Digital"
APP_ENV=production
APP_KEY=base64:8dQ7xw/kM9EYMV4cUkzKgET8jF4P0M0TOmmqN05RN2w=
APP_DEBUG=false
APP_URL=https://hotlistdigital.com

# Database - PostgreSQL
DB_CONNECTION=pgsql
DB_HOST=<your-postgres-host>
DB_PORT=5432
DB_DATABASE=hotlist_crm
DB_USERNAME=<your-db-user>
DB_PASSWORD=<your-db-password>

# Cache & Sessions - Redis
CACHE_STORE=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
REDIS_HOST=<your-redis-host>
REDIS_PORT=6379
REDIS_PASSWORD=<your-redis-password>

# Session Configuration
SESSION_LIFETIME=9999
SESSION_DOMAIN=.hotlistdigital.com

# Mail Configuration
MAIL_MAILER=smtp
MAIL_HOST=<your-smtp-host>
MAIL_PORT=587
MAIL_USERNAME=<your-mail-username>
MAIL_PASSWORD=<your-mail-password>
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="noreply@hotlistdigital.com"
MAIL_FROM_NAME="HotList Digital"

# Wave Settings
WAVE_DEMO=false
WAVE_DOCS=false
WAVE_BAR=false

# Stripe Configuration
BILLING_PROVIDER=stripe
STRIPE_PUBLISHABLE_KEY=<your-stripe-publishable-key>
STRIPE_SECRET_KEY=<your-stripe-secret-key>
STRIPE_WEBHOOK_SECRET=<your-stripe-webhook-secret>
```

### 2. Domain Configuration

#### In Coolify:
1. Add both domains to your application:
   - `hotlistdigital.com`
   - `crm.hotlistai.com`
2. Enable SSL/TLS certificates for both domains
3. Set `hotlistdigital.com` as the primary domain

#### DNS Configuration:
Point both domains to your Coolify server's IP address:
```
A     hotlistdigital.com     -> <your-coolify-ip>
A     crm.hotlistai.com      -> <your-coolify-ip>
CNAME www.hotlistdigital.com -> hotlistdigital.com
```

### 3. Database Setup

Before first deployment, create the PostgreSQL database:

```sql
CREATE DATABASE hotlist_crm;
CREATE USER hotlist_user WITH ENCRYPTED PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE hotlist_crm TO hotlist_user;
```

### 4. Deploy

1. Push your code to the Git repository
2. In Coolify, click "Deploy"
3. Monitor the build logs
4. Once deployed, run the following commands in Coolify's terminal:

```bash
php artisan migrate --force
php artisan db:seed --force
php artisan storage:link
```

### 5. Create Admin User

Access the Coolify terminal for your app and run:

```bash
php artisan wave:create-user
```

Follow the prompts to create your admin user.

### 6. Configure Stripe Webhooks

1. Go to Stripe Dashboard > Webhooks
2. Add a new endpoint:
   - URL: `https://hotlistdigital.com/webhook/stripe`
   - Events: Select all subscription and payment events
3. Copy the webhook secret to your environment variables

## Post-Deployment

### Verify Installation
- Visit `https://hotlistdigital.com` - Should show public site
- Visit `https://crm.hotlistai.com/admin` - Should show admin login
- Visit `https://hotlistdigital.com/register` - Test registration flow

### Configure Application
1. Log in to admin panel at `crm.hotlistai.com/admin`
2. Set up subscription plans
3. Configure email templates
4. Customize branding and themes

## Maintenance

### Update Application
```bash
git pull origin main
# Coolify will auto-deploy if auto-deployment is enabled
```

### Clear Cache
```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
php artisan route:clear
```

### Database Backup
Set up automated backups in Coolify for your PostgreSQL database.

## Troubleshooting

### Common Issues

1. **500 Error on Deployment**
   - Check logs: `Coolify > Application > Logs`
   - Verify all environment variables are set
   - Ensure database connection is working

2. **Assets Not Loading**
   - Run: `php artisan storage:link`
   - Check file permissions on storage directory

3. **Session Issues**
   - Verify Redis connection
   - Check SESSION_DOMAIN is set correctly

## Support

For issues or questions, contact the development team.

---

**Built with Laravel Wave** | Powered by Coolify
