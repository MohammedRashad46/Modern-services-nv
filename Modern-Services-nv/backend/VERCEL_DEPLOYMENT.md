# Vercel Backend Deployment Guide

This guide will help you deploy your Express.js backend to Vercel.

## 📋 Prerequisites

1. **Vercel Account** - Sign up at [vercel.com](https://vercel.com) (free account works)
2. **GitHub Repository** - Your code should be pushed to GitHub
3. **MongoDB Atlas** - Your MongoDB connection string ready
4. **Environment Variables** - List of all environment variables needed

---

## 🚀 Step-by-Step Deployment

### Step 1: Install Vercel CLI (Optional but Recommended)

```bash
npm install -g vercel
```

### Step 2: Navigate to Backend Directory

```bash
cd backend
```

### Step 3: Deploy to Vercel

**Option A: Using Vercel CLI**

```bash
vercel
```

Follow the prompts:

- Set up and deploy? **Yes**
- Which scope? (Select your account)
- Link to existing project? **No** (for first deployment)
- What's your project's name? **modern-services-backend** (or your preferred name)
- In which directory is your code located? **./** (current directory)

**Option B: Using Vercel Dashboard (Recommended for first time)**

1. Go to [vercel.com/dashboard](https://vercel.com/dashboard)
2. Click **"Add New"** → **"Project"**
3. Import your GitHub repository: `MohammedRashad46/Modern-services-nv`
4. Configure the project:
   - **Framework Preset**: Other
   - **Root Directory**: `Modern-Services-nv/backend`
   - **Build Command**: Leave empty (or `npm install`)
   - **Output Directory**: Leave empty
   - **Install Command**: `npm install`

### Step 4: Configure Environment Variables

In Vercel Dashboard:

1. Go to your project → **Settings** → **Environment Variables**
2. Add the following variables:

```
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/database?retryWrites=true&w=majority
NODE_ENV=production
PORT=5000
FRONTEND_URL=https://your-frontend-domain.com
SMTP_HOST=smtp.hostinger.com
SMTP_PORT=465
SMTP_USER=info@modernservices.org.uk
SMTP_PASSWORD=your_email_password
CONTACT_EMAIL=info@modernservices.org.uk
```

**Important Notes:**

- Replace `MONGO_URI` with your actual MongoDB Atlas connection string
- Replace `FRONTEND_URL` with your frontend domain (e.g., `https://modernservices.org.uk`)
- Add all other environment variables from your `.env` file

### Step 5: Redeploy

After adding environment variables:

1. Go to **Deployments** tab
2. Click the **"..."** menu on the latest deployment
3. Select **"Redeploy"**

Or trigger a new deployment by pushing to your GitHub repository.

---

## 🔧 Configuration Files

The following files have been created for Vercel:

### `vercel.json`

- Configures Vercel to use Node.js runtime
- Routes all requests to the API handler

### `api/index.js`

- Serverless function handler for Vercel
- Exports your Express app

### Updated `server.js`

- Detects Vercel environment
- Doesn't start HTTP server on Vercel (Vercel handles it)
- Updated CORS to allow Vercel domains

---

## ✅ Verify Deployment

After deployment, you'll get a URL like:

```
https://modern-services-backend.vercel.app
```

Test your API endpoints:

1. **Health Check:**

   ```
   https://your-app.vercel.app/api/health
   ```

2. **Root Endpoint:**

   ```
   https://your-app.vercel.app/
   ```

3. **Test API Endpoints:**
   ```
   https://your-app.vercel.app/api/testimonials
   https://your-app.vercel.app/api/blogs
   ```

---

## 🔄 Updating Your Frontend

After deploying, update your frontend `.env` file:

```env
VITE_API_URL=https://your-backend.vercel.app/api
```

Or if you have a custom domain:

```env
VITE_API_URL=https://api.modernservices.org.uk/api
```

---

## 🌐 Custom Domain (Optional)

1. Go to **Settings** → **Domains**
2. Add your custom domain (e.g., `api.modernservices.org.uk`)
3. Follow DNS configuration instructions
4. Wait for DNS propagation (can take up to 24 hours)

---

## 📝 Important Notes

### CORS Configuration

The backend is configured to allow requests from:

- Localhost (development)
- `modernservices.org.uk` (production)
- Your Vercel frontend URL (if applicable)

If you need to add more domains, update the `allowedOrigins` array in `server.js`.

### MongoDB Connection

- Make sure your MongoDB Atlas IP whitelist includes `0.0.0.0/0` (all IPs) or Vercel's IP ranges
- Vercel uses dynamic IPs, so allowing all IPs is recommended for serverless functions

### Cold Starts

- Vercel serverless functions may have a "cold start" delay on first request
- This is normal and subsequent requests will be faster
- Consider upgrading to Vercel Pro for better performance

### Environment Variables

- Never commit `.env` files to GitHub
- Always add environment variables in Vercel Dashboard
- Variables are encrypted and secure

---

## 🐛 Troubleshooting

### Issue: "Module not found"

**Solution:** Make sure all dependencies are in `package.json` and run `npm install` locally first.

### Issue: "MongoDB connection failed"

**Solution:**

- Check your `MONGO_URI` environment variable
- Verify MongoDB Atlas IP whitelist includes all IPs
- Check MongoDB Atlas connection string format

### Issue: "CORS error"

**Solution:**

- Add your frontend URL to the `allowedOrigins` array in `server.js`
- Redeploy after making changes

### Issue: "Function timeout"

**Solution:**

- Vercel free tier has 10-second timeout for serverless functions
- Optimize your database queries
- Consider upgrading to Vercel Pro for longer timeouts

---

## 📚 Additional Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Node.js Guide](https://vercel.com/docs/concepts/functions/serverless-functions/runtimes/node-js)
- [Express on Vercel](https://vercel.com/guides/express-js-on-vercel)

---

## ✅ Deployment Checklist

- [ ] Code pushed to GitHub
- [ ] Vercel project created
- [ ] Root directory set to `backend`
- [ ] Environment variables added
- [ ] Deployment successful
- [ ] Health check endpoint working
- [ ] Frontend API URL updated
- [ ] CORS configured correctly
- [ ] MongoDB connection working

---

**Need Help?** Check Vercel's deployment logs in the dashboard for detailed error messages.
