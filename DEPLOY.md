# Netlify Deployment Guide

## Option 1: Netlify Drop (Easiest - No Account Required for Testing)

1. **Visit Netlify Drop**: Go to https://app.netlify.com/drop

2. **Drag and Drop**:
   - Simply drag the entire folder containing:
     - `index.html`
     - `styles.css`
     - `netlify.toml`
   - Or drag the `skywavehost-deploy.tar.gz` file

3. **Get Your URL**: Netlify will instantly deploy your site and give you a URL like:
   - `https://[random-name].netlify.app`

4. **Optional - Claim Your Site**:
   - Click "Claim this site" to manage it
   - Sign up/login to customize the URL and add a custom domain

---

## Option 2: GitHub + Netlify (Recommended for Production)

1. **Push to GitHub** (if not already done):
   ```bash
   git remote add github https://github.com/yourusername/skywavehost.git
   git push github claude/create-landing-page-01MnNEQAcVD4yXVbysmEVw2V
   ```

2. **Connect to Netlify**:
   - Go to https://app.netlify.com
   - Click "Add new site" → "Import an existing project"
   - Choose GitHub and select your repository
   - Netlify will auto-detect settings from `netlify.toml`
   - Click "Deploy site"

3. **Automatic Deployments**: Every push to your branch will automatically redeploy!

---

## Option 3: Netlify CLI (For Developers)

If you have a Netlify account and want to deploy from command line:

```bash
# Login to Netlify (opens browser)
netlify login

# Deploy to production
netlify deploy --prod --dir .

# Or deploy a draft first
netlify deploy --dir .
```

---

## Custom Domain Setup

After deployment, you can add a custom domain:

1. Go to your site settings in Netlify
2. Click "Domain settings"
3. Add your custom domain (e.g., `www.skywavehost.com`)
4. Update your DNS records as instructed

---

## Files Included in Deployment

- `index.html` - Main landing page
- `styles.css` - All styling and animations
- `netlify.toml` - Netlify configuration
- `README.md` - Documentation

---

## Quick Deploy Package

A compressed deployment package has been created: `skywavehost-deploy.tar.gz`

You can drag this file directly to https://app.netlify.com/drop
