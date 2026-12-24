# MonsoonMesh - Quick Deploy to Production (5 Minutes)

**Goal**: Get MonsoonMesh live on the internet for FREE  
**Time**: ~5 minutes setup + 5-10 minutes deployment  
**Cost**: FREE (forever, within free tier)

---

## 🚀 **Choose Your Platform**

### **Option A: Railway.app (EASIEST - Recommended)**

#### **Step 1: Sign Up**
```
1. Go to https://railway.app
2. Click "Sign Up"
3. Connect with GitHub (easiest)
```

#### **Step 2: Import Project**
```
1. Dashboard → "Create New Project"
2. Choose "GitHub Repo"
3. Find "MonsoonMesh" in your repos
4. Click "Deploy"
```

#### **Step 3: Wait for Auto-Deploy**
```
Railway automatically:
✓ Detects docker-compose.yml
✓ Provisions PostgreSQL database
✓ Provisions Redis cache
✓ Builds Docker image
✓ Deploys to live server
✓ Gives you live URL

Time: 5-10 minutes
```

#### **Step 4: Set Environment Variables**
```
In Railway Dashboard:
1. Go to "Variables"
2. Add:
   NODE_ENV=production
   PORT=3000
   JWT_SECRET=your-random-secret-here
   WEB_ORIGIN=https://your-url.up.railway.app

3. Click "Save"
4. App redeploys automatically
```

#### **Step 5: Access Live App**
```
Your app is now live at:
https://your-app.up.railway.app

Login with:
Email: reporter@test.com
Password: Test@123456
```

**That's it! You're live! 🎉**

---

### **Option B: Render.com**

#### **Step 1: Sign Up**
```
1. Go to https://render.com
2. Sign up with GitHub
```

#### **Step 2: Create New Service**
```
Dashboard → "New Web Service"
Connect your GitHub repo
Select: MonsoonMesh
Branch: main
```

#### **Step 3: Configure**
```
Build Command:
  npm run build

Start Command:
  npm run start:prod

Environment: Node
Plan: Free
```

#### **Step 4: Create Database**
```
1. Create new PostgreSQL service
2. Create new Redis service
3. Copy connection URLs
4. Add to environment variables
```

#### **Step 5: Set Variables**
```
In Environment:
NODE_ENV=production
DATABASE_URL=your-postgres-url
REDIS_URL=your-redis-url
JWT_SECRET=your-random-secret
WEB_ORIGIN=https://your-render-url.onrender.com
```

#### **Step 6: Deploy**
```
Click Deploy
Wait 5-10 minutes
App goes live
```

---

### **Option C: Docker Locally (Then Deploy)**

#### **Local Testing**
```bash
# Create .env file
cp .env.example .env.production
# Edit .env.production with real values

# Run with production docker-compose
docker-compose -f docker-compose.prod.yml up -d

# Access at http://localhost:3000
```

#### **Then Deploy to Any Cloud**
See DEPLOY_PRODUCTION.md for AWS/GCP/Azure instructions

---

## 🔧 **Environment Variables Explained**

| Variable | Required | What To Put |
|----------|----------|------------|
| `NODE_ENV` | Yes | `production` |
| `PORT` | Yes | `3000` |
| `JWT_SECRET` | Yes | Random 32+ characters (use: `openssl rand -base64 32`) |
| `WEB_ORIGIN` | Yes | Your deployed URL (e.g., `https://app.railway.app`) |
| `DATABASE_URL` | Yes | Provided by platform (copy from dashboard) |
| `REDIS_URL` | Yes | Provided by platform (copy from dashboard) |
| Other APIs | No | Leave blank (uses demo data) |

---

## ✅ **Verify Your Deployment**

### **Check if Live**
```bash
# Replace with your actual URL
curl https://your-app.up.railway.app/health
# Should return: {"status":"ok"}
```

### **Try Login**
```bash
# Get JWT token
curl -X POST https://your-app.up.railway.app/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"reporter@test.com","password":"Test@123456"}'

# Should return: {"token":"eyJhbGc...","user":{...}}
```

### **Check Incidents**
```bash
# Replace TOKEN with JWT from login
curl https://your-app.up.railway.app/api/incidents \
  -H "Authorization: Bearer TOKEN"

# Should return incident list
```

---

## 🎯 **Quick Troubleshooting**

### **Build Failed**
```
Check logs:
1. Railway/Render dashboard → Logs
2. Look for error message
3. Common fixes:
   - npm install error? → npm ci instead
   - TypeScript error? → npm run build locally to test
   - Missing env var? → Check Variables tab
```

### **App Won't Start**
```
Check:
1. Database URL correct? (copy from dashboard)
2. Redis URL correct?
3. All env vars set?
4. Any error logs?

SSH into service (if supported):
railway run bash
# or
render run bash
```

### **Can't Login**
```
1. Check demo account exists (usually auto-seeded)
2. Try: reporter@test.com / Test@123456
3. Check database migrations ran
4. Look at logs for auth errors
```

### **Slow Performance**
```
1. First request slow? Normal (cold start)
2. Subsequent requests slow? Check:
   - Database indexes
   - Redis caching
   - Browser DevTools (network tab)

3. Solution: Upgrade plan if needed
```

---

## 📊 **Free Tier Limits**

### **Railway.app**
- **Cost**: Free up to $5 credit/month (usually covers everything)
- **Uptime**: 500 hours/month per service (24/7 is ~720 hours)
- **Databases**: Included
- **Solution**: Very rarely goes down, most projects stay free

### **Render.com**
- **Cost**: FREE
- **Uptime**: 750 hours/month (covers 24/7)
- **Databases**: Included but free tier spins down after 15 min inactivity
- **Solution**: Upgrade to paid to remove spin-down (~$6/month)

### **What Does This Mean?**
- Your app stays live 24/7 on free tier
- You only pay if you exceed limits (rarely happens)
- Perfect for portfolio projects

---

## 🎓 **What Happens After Deploy**

### **Auto-Deploy on GitHub Push**
```
You push to GitHub → Platform detects
                  → Rebuilds
                  → Tests
                  → Deploys
                  → Live (3-10 min)

No manual steps needed!
```

### **Monitor**
```
1. Railway/Render dashboard shows:
   - Build status
   - Live logs
   - Performance metrics
   - Deployment history

2. Access monitoring:
   - prometheus: :9090/metrics
   - grafana: :3001/dashboard
```

---

## 🚨 **Important Notes**

### **Don't Commit Secrets**
```
✓ DO: Set JWT_SECRET in platform dashboard
✗ DON'T: Put real JWT_SECRET in .env file and commit

The .env.production file is a TEMPLATE only
```

### **Database Persistence**
```
Your data persists even if app crashes
PostgreSQL and Redis keep data on disk
Auto-backup (some platforms provide)
```

### **Logs**
```
All logs viewable in platform dashboard
Check logs if something breaks
Logs rotate automatically (don't fill disk)
```

### **Scaling**
```
Free tier handles ~1000 concurrent users
If needed, upgrade plan
Or replicate setup on multiple platforms
```

---

## 🎉 **You're Done!**

Your MonsoonMesh is now:
- ✅ Live on the internet
- ✅ Accessible from anywhere
- ✅ Has real database
- ✅ Has real caching
- ✅ Has real monitoring
- ✅ FREE

**Share your URL with recruiters!**

Example: `https://monsoonmesh-production.up.railway.app`

---

## 📚 **Next Steps**

1. **Share the URL**
   - Add to resume
   - Send to recruiters
   - Share on LinkedIn

2. **Monitor**
   - Check dashboard weekly
   - Review logs
   - Monitor performance

3. **Scale (If Needed)**
   - If traffic increases
   - Upgrade plan
   - Add more resources

4. **Maintain**
   - Push code fixes → auto-deploys
   - Database backups handled by platform
   - Security patches auto-applied

---

**Questions?** Check DEPLOY_PRODUCTION.md for detailed guides.

**Ready?** Pick your platform and deploy! 🚀

