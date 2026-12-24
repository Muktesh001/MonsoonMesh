# MonsoonMesh - Production Deployment Guide

**Status**: Ready for production  
**Free Hosting Options**: Railway.app, Render.com, Heroku (limited free tier)  
**Estimated Cost**: FREE (within free tier limits)

---

## 🚀 **Quick Start (5 Minutes)**

### **Option 1: Railway.app (Recommended - Easiest)**

**Step 1: Create Railway Account**
- Go to https://railway.app
- Sign up with GitHub (free)

**Step 2: Connect GitHub Repository**
- Dashboard → New Project → GitHub Repo
- Select: `Muktesh001/MonsoonMesh`
- Authorize Railway

**Step 3: Configure Services**

Railway will auto-detect services. Configure:

```
PostgreSQL:
  - Click "Add Database" → PostgreSQL
  - Railway creates database automatically
  - Copy DATABASE_URL from connection string

Redis:
  - Click "Add Service" → Redis
  - Railway creates Redis automatically
  - Copy REDIS_URL from connection string
```

**Step 4: Set Environment Variables**

In Railway dashboard → Variables:

```
NODE_ENV=production
PORT=3000
JWT_SECRET=your-secret-key-generate-random-32-char
WEB_ORIGIN=https://your-app.up.railway.app
UPLOAD_DIR=/app/uploads
UPLOAD_MAX_BYTES=5242880
```

**Step 5: Deploy**
- Railway auto-deploys when you push to GitHub
- Or manually trigger: "Deploy"
- Wait 3-5 minutes for build to complete

**Step 6: Access Live**
- Railway shows your URL: `https://your-app.up.railway.app`
- Login: `reporter@test.com` / `Test@123456`

**Cost**: FREE (500 hours/month ≈ always on)

---

### **Option 2: Render.com**

**Step 1: Create Account**
- Go to https://render.com
- Sign up with GitHub (free)

**Step 2: Create New Service**
- Dashboard → New Service → Web Service
- Connect GitHub repo
- Select branch: `main`

**Step 3: Configure**

```
Build Command: npm run build
Start Command: npm run start:prod
Environment: Node
Plan: Free
```

**Step 4: Set Environment Variables**
- In Settings → Environment
- Add all variables from `.env.production`

**Step 5: Provision Database**
- Create PostgreSQL database (Render offers free tier)
- Create Redis (or use Railway for Redis, Render for API)

**Step 6: Deploy**
- Render auto-deploys on GitHub push
- Wait for build (5-10 minutes first time)

**Cost**: FREE (750 hours/month)

---

### **Option 3: Docker + Any Cloud (AWS, GCP, Azure)**

#### **AWS Free Tier (12 months free)**

**Using AWS App Runner (simplest):**

```bash
# 1. Push Docker image to AWS ECR
aws ecr get-login-password | docker login --username AWS --password-stdin <account>.dkr.ecr.us-east-1.amazonaws.com
docker build -f Dockerfile.prod -t monsoonmesh:latest .
docker tag monsoonmesh:latest <account>.dkr.ecr.us-east-1.amazonaws.com/monsoonmesh:latest
docker push <account>.dkr.ecr.us-east-1.amazonaws.com/monsoonmesh:latest

# 2. Create App Runner service
# AWS Console → App Runner → Create Service
# Source: ECR image
# Select pushed image
# Set environment variables
# Deploy
```

#### **GCP Free Tier (Always free)**

```bash
# 1. Build and push to Google Cloud Registry
gcloud auth configure-docker
docker build -f Dockerfile.prod -t monsoonmesh:latest .
docker tag monsoonmesh gcr.io/PROJECT_ID/monsoonmesh:latest
docker push gcr.io/PROJECT_ID/monsoonmesh:latest

# 2. Deploy to Cloud Run
gcloud run deploy monsoonmesh \
  --image gcr.io/PROJECT_ID/monsoonmesh:latest \
  --platform managed \
  --region us-central1 \
  --memory 512Mi \
  --cpu 1 \
  --set-env-vars NODE_ENV=production,DATABASE_URL=your-db-url,REDIS_URL=your-redis-url
```

#### **Azure Free Tier (Always free)**

```bash
# 1. Create Container Registry
az acr create --resource-group myResourceGroup --name monsoonmesh --sku Basic

# 2. Build and push
az acr build --registry monsoonmesh -f Dockerfile.prod --image monsoonmesh:latest .

# 3. Deploy to App Service
az appservice plan create --name monsoonmesh --resource-group myResourceGroup --sku B1 --is-linux
az webapp create --resource-group myResourceGroup --plan monsoonmesh --name monsoonmesh-app --deployment-container-image-name monsoonmesh:latest
```

---

## 📋 **Deployment Checklist**

Before deploying, verify:

- [ ] All environment variables set (see `.env.production`)
- [ ] Database connection URL working
- [ ] Redis connection URL working
- [ ] JWT_SECRET is random 32+ characters
- [ ] WEB_ORIGIN matches deployment URL
- [ ] All services healthy (health checks pass)
- [ ] Database migrations run on startup
- [ ] Demo user data seeded

---

## 🔐 **Security Checklist**

- [ ] JWT_SECRET is strong (use `openssl rand -base64 32`)
- [ ] Database password is strong
- [ ] CORS origin is correct (not `*`)
- [ ] Rate limiting enabled
- [ ] HTTPS enforced (platform auto-provides)
- [ ] No secrets in git (use `.env.production` for reference only)
- [ ] Logs don't contain sensitive data
- [ ] Upload directory secured

---

## 🛠️ **Environment Variables Explained**

| Variable | Required | Example | Purpose |
|----------|----------|---------|---------|
| `NODE_ENV` | Yes | `production` | Disables debugging, optimizes performance |
| `PORT` | Yes | `3000` | Port the API listens on |
| `DATABASE_URL` | Yes | `postgres://...` | PostgreSQL connection string |
| `REDIS_URL` | Yes | `redis://...` | Redis connection string |
| `JWT_SECRET` | Yes | Random 32 chars | Signing JWT tokens |
| `WEB_ORIGIN` | Yes | `https://app.railway.app` | CORS origin for frontend |
| `UPLOAD_DIR` | No | `/app/uploads` | Where to store uploaded images |
| `IMD_API_KEY` | No | `api-key` | India Meteorological Department API |
| `NASA_GPM_API_KEY` | No | `api-key` | NASA Global Precipitation Measurement |
| `OPENWEATHER_API_KEY` | No | `api-key` | OpenWeatherMap API |

---

## 🚀 **Post-Deployment**

### **Verify Deployment**

```bash
# Check API is running
curl https://your-app.up.railway.app/api/health

# Try login
curl -X POST https://your-app.up.railway.app/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"reporter@test.com","password":"Test@123456"}'

# Check database connection
curl https://your-app.up.railway.app/api/incidents \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### **Monitor**

- **Railway.app**: Dashboard shows logs, metrics, deployments
- **Render.com**: Logs tab shows real-time output
- **Custom**: Use Sentry (error tracking) + DataDog (monitoring)

### **Scale (If Needed)**

- **Railway**: Upgrade plan (goes to paid)
- **Render**: Upgrade plan to get more resources
- **AWS/GCP/Azure**: Increase replicas, upgrade instance type

---

## 🔄 **Deployment Pipeline**

Every push to GitHub:

1. Platform detects change
2. Runs `npm run build` (compiles TypeScript)
3. Builds Docker image
4. Pushes to container registry
5. Runs migrations
6. Seeds demo data
7. Starts API server
8. Health checks verify service
9. Routes traffic to new instance
10. App live with new code

**Total time**: 3-10 minutes (first deploy 10-15 min)

---

## 📊 **Free Tier Limits**

### **Railway.app**
- 500 hours/month per service (≈ 24/7 uptime)
- 1 GB bandwidth/month
- Databases included
- **Cost**: $5/month after free credits (but free tier covers most)

### **Render.com**
- 750 hours/month per service
- Databases included
- Spinning down after 15 min inactivity
- **Cost**: FREE for 750 hours/month

### **Heroku** (No longer free)
- ~~Free tier discontinued~~
- Cheapest: $7/month for hobby dyno

### **AWS**
- 750 hours EC2 per month (12 months)
- RDS database included
- **Cost**: FREE for 12 months, then $0.012/hour

### **GCP**
- Cloud Run: First 2M requests free/month
- Cloud SQL: 365 days free tier
- **Cost**: Mostly FREE (pay for what exceeds free tier)

### **Azure**
- App Service: B1 Free tier 60 min/day
- Or B1 Standard: $12/month
- Databases: Some free, most paid
- **Cost**: FREE or $12+/month

---

## ⚠️ **Known Limitations (Free Tier)**

- **No persistent uploads storage** (Railway/Render use ephemeral storage)
  - Solution: Use S3/Cloud Storage for uploads
- **Limited database connections**
- **Limited concurrent requests** (may rate-limit)
- **No auto-scaling** (stays at 1 instance)
- **Slower cold starts** (3-5 seconds first request after inactivity)

---

## 🎯 **Recommended Setup (Best Free Option)**

**Railway.app + PostgreSQL + Redis (All free tier)**

```
Cost: FREE
Setup: 5 minutes
Performance: Good for 100-1000 concurrent users
```

```
GitHub → Railway.app auto-deploys
        → PostgreSQL (auto-provisioned)
        → Redis (auto-provisioned)
        → Live at https://your-app.up.railway.app
```

---

## 📝 **Example Railway.app Deployment**

### **1. Create GitHub Token**
```
GitHub Settings → Developer Settings → Personal access tokens → Generate new token
Scope: repo, admin:repo_hook
Save token
```

### **2. Connect Railway to GitHub**
```
Railway.app → Dashboard → Connect GitHub
Authorize Railway.app
Select MonsoonMesh repository
```

### **3. Auto-deploy Setup**
```
Railway automatically deploys on every push to main branch
No manual steps needed after initial setup
```

### **4. Database Setup**
```
In Railway:
1. Click "Add Service"
2. Select "Database" → PostgreSQL
3. Railway provisions database
4. DATABASE_URL auto-populated in environment

For Redis:
1. Click "Add Service"
2. Select "Database" → Redis
3. Railway provisions Redis
4. REDIS_URL auto-populated in environment
```

### **5. Environment Variables**
```
In Railway Variables tab, add:
NODE_ENV=production
PORT=3000
JWT_SECRET=<generate-random>
WEB_ORIGIN=https://monsoonmesh-production-<random>.up.railway.app
```

### **6. Deploy Button**
```
Click "Deploy" in Railway dashboard
Watch build logs
App goes live when complete
Access at https://monsoonmesh-production-<random>.up.railway.app
```

---

## 🆘 **Troubleshooting**

### **Build Fails**
```
Check logs for:
- npm install errors (check package-lock.json)
- TypeScript compilation errors (npm run build locally first)
- Missing dependencies

Solution: Push fix to GitHub, auto-redeploy
```

### **App Won't Start**
```
Check:
- Database connection working (use psql)
- Redis connection working (redis-cli)
- All environment variables set
- Migrations ran successfully

Log into platform console:
railway run bash
# or
render run bash
```

### **Slow Performance**
```
Check:
- Database indexes created
- Redis caching working
- No N+1 queries

Solution: Upgrade plan or add more replicas
```

### **Database Errors**
```
If migrations fail:
1. SSH into container
2. Run migrations manually: node apps/api/dist/scripts/migrate.js
3. Check database logs

If connection pooling issues:
- Increase DB_POOL_MAX in environment
```

---

## 📚 **Additional Resources**

- **Railway Docs**: https://docs.railway.app
- **Render Docs**: https://render.com/docs
- **Docker Best Practices**: https://docs.docker.com/develop/dev-best-practices/
- **Node.js Production**: https://nodejs.org/en/docs/guides/nodejs-docker-webapp/

---

## ✅ **You're Production Ready!**

Your MonsoonMesh is fully containerized and ready to deploy. Choose your hosting:

- **Easiest**: Railway.app (auto-everything, 5 min setup)
- **Most Free**: Render.com or GCP (750 hours + free databases)
- **Most Powerful**: AWS or Azure (but need credit card)

All options support auto-deployment from GitHub. Push code → Deployed live!

**Next Step**: Choose hosting, connect GitHub, deploy! 🚀

