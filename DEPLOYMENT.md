# Deployment Guide - Student Portfolio Hub

## Quick Deploy Options

### 1. Deploy to Vercel (Recommended)
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts
4. Your app will be live at: `https://your-project.vercel.app`

**Or use Vercel Dashboard:**
- Go to [vercel.com](https://vercel.com)
- Import your GitHub repository
- Vercel will auto-detect settings
- Click Deploy

### 2. Deploy to Netlify
1. Install Netlify CLI: `npm i -g netlify-cli`
2. Run: `netlify deploy --prod`
3. Your app will be live at: `https://your-project.netlify.app`

**Or use Netlify Dashboard:**
- Go to [netlify.com](https://netlify.com)
- Drag and drop your `dist` folder after running `npm run build`
- Or connect your GitHub repository

### 3. Deploy to GitHub Pages
1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json scripts:
   ```json
   "predeploy": "npm run build",
   "deploy": "gh-pages -d dist"
   ```
3. Add to vite.config.js:
   ```js
   base: '/student-portfolio/'
   ```
4. Run: `npm run deploy`
5. Enable GitHub Pages in repository settings

### 4. Deploy to Render
- Go to [render.com](https://render.com)
- Connect your GitHub repository
- Build Command: `npm run build`
- Publish Directory: `dist`
- Click Deploy

## Build Commands
- Development: `npm run dev`
- Production Build: `npm run build`
- Preview Build: `npm run preview`

## Environment Variables (if needed)
Create `.env` file:
```
VITE_API_URL=your_api_url
```

## Live Demo Links
After deployment, your app will be accessible at:
- Vercel: `https://student-portfolio-hub.vercel.app`
- Netlify: `https://student-portfolio-hub.netlify.app`
- GitHub Pages: `https://yourusername.github.io/student-portfolio/`

## Notes
- Make sure all dependencies are in package.json
- Test build locally with `npm run build` before deploying
- Check browser console for any errors after deployment
