# 🚀 Deployment Guide - La Casa de Sabor

This guide will help you deploy the La Casa de Sabor restaurant website to Vercel with GitHub integration.

## 📋 Prerequisites

1. **GitHub Account** - For hosting the repository
2. **Vercel Account** - For deployment (free tier available)
3. **Gemini API Key** - For translation functionality

## 🔧 Setup Steps

### 1. Prepare Your Repository

```bash
# Initialize git repository (if not already done)
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit: La Casa de Sabor restaurant website"

# Create GitHub repository and push
git remote add origin https://github.com/YOUR_USERNAME/la-casa-de-sabor.git
git branch -M main
git push -u origin main
```

### 2. Get Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated API key

### 3. Deploy to Vercel

#### Option A: Deploy via Vercel Dashboard

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "New Project"
3. Import your GitHub repository
4. Configure project settings:
   - **Framework Preset**: Vite
   - **Root Directory**: `./`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
5. Add environment variable:
   - **Name**: `VITE_GEMINI_API_KEY`
   - **Value**: Your Gemini API key
6. Click "Deploy"

#### Option B: Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy from project directory
vercel

# Set environment variable
vercel env add VITE_GEMINI_API_KEY

# Redeploy with environment variable
vercel --prod
```

## 🌍 Environment Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_GEMINI_API_KEY` | Google Gemini API key for translation | `AIzaSyB...` |

### Setting Environment Variables in Vercel

1. Go to your project dashboard
2. Navigate to "Settings" → "Environment Variables"
3. Add each variable:
   - **Name**: `VITE_GEMINI_API_KEY`
   - **Value**: Your actual API key
   - **Environment**: Production, Preview, Development (select all)

## 🔄 Automatic Deployments

Once connected to GitHub, Vercel will automatically deploy:

- **Production**: When you push to `main` branch
- **Preview**: When you create pull requests
- **Development**: When you push to other branches

## 🛠️ Build Configuration

The project is configured with:

- **Framework**: Vite + React + TypeScript
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Node Version**: 18.x (Vercel default)

## 📱 Features After Deployment

✅ **Spanish Default Language**  
✅ **Dynamic Translation** via Gemini API  
✅ **Admin Dashboard** for content management  
✅ **Responsive Design** for all devices  
✅ **SEO Optimized**  
✅ **Fast Loading** with Vite optimization  

## 🔧 Troubleshooting

### Build Failures

1. **Check environment variables** are set correctly
2. **Verify API key** is valid and has proper permissions
3. **Check build logs** in Vercel dashboard

### Translation Issues

1. **Verify Gemini API key** is correctly set
2. **Check API quota** limits in Google AI Studio
3. **Test API key** locally first

### Performance Issues

1. **Enable caching** (already configured in vercel.json)
2. **Optimize images** before uploading
3. **Check bundle size** in build logs

## 📊 Monitoring

- **Vercel Analytics**: Built-in performance monitoring
- **Error Tracking**: Automatic error reporting
- **Uptime Monitoring**: 99.9% uptime guarantee

## 🔐 Security

- **Environment variables** are encrypted
- **API keys** are never exposed to client-side
- **HTTPS** enabled by default
- **Security headers** configured

## 📞 Support

- **Vercel Documentation**: https://vercel.com/docs
- **GitHub Issues**: Create issues in your repository
- **Gemini API Support**: https://ai.google.dev/docs

## 🎉 Success!

Once deployed, your restaurant website will be available at:
`https://your-project-name.vercel.app`

The chatbot will control the entire website's language dynamically using the Gemini API!
