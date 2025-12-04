# GitHub Pages Setup Guide

## Quick Setup Instructions

Once you create your GitHub repository, follow these steps to enable GitHub Pages:

### 1. Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `card-converter` (or your preferred name)
3. Make it **Public** (required for free GitHub Pages)
4. Click "Create repository"

### 2. Push Your Code

```bash
# If you haven't initialized git yet
git init
git add .
git commit -m "Initial commit"

# Add your GitHub repo as remote
git remote add origin https://github.com/ant8ai/card-converter.git
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Scroll down to **Pages** (left sidebar)
4. Under **Source**, select:
   - **Deploy from a branch**
   - **Branch**: `main`
   - **Folder**: `/docs`
5. Click **Save**

### 4. Your URLs (after setup)

Once GitHub Pages is enabled (takes 1-2 minutes), your URLs will be:

- **Privacy Policy**: `https://ant8ai.github.io/card-converter/privacy-policy.html`
- **Terms of Service**: `https://ant8ai.github.io/card-converter/terms-of-service.html`
- **Support**: `https://ant8ai.github.io/card-converter/support.html`

**Note**: Replace `card-converter` with your actual repository name if different.

### 5. For App Store Submission

Use these URLs when filling out:
- **Apple App Store**: Privacy Policy URL field
- **Google Play Store**: Privacy Policy URL and Support URL fields

### Troubleshooting

- **Pages not showing?** Wait 1-2 minutes after enabling, then refresh
- **404 errors?** Make sure the files are in the `/docs` folder and committed
- **Want custom domain?** You can add a CNAME file in the `/docs` folder later

