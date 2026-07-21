# 🎯 Magnaite Marketing Dashboard
**Automated, real-time marketing metrics from all social platforms and ads networks**

---

## Overview

This dashboard automatically pulls data daily from:
- ✅ **Social Media:** Instagram, TikTok, LinkedIn, YouTube, Facebook, X/Twitter, Snapchat, Pinterest
- ✅ **Advertising:** Google Ads, Google Analytics
- ✅ **Website:** test.magnaite.com analytics
- ✅ **Auto-updates:** Daily at 2 AM GST (zero manual work after setup)
- ✅ **Branded:** Magnaite dark theme + purple accent
- ✅ **Real-time refresh:** Dashboard checks every 5 minutes

---

## Files Included

```
magnaite-dashboard/
├── dashboard.html         # Frontend UI (Magnaite branded)
├── server.js              # Node.js backend (pulls API data)
├── package.json           # Dependencies
├── .env.example           # Template for API keys
├── dashboard-data.json    # Data storage (auto-created)
└── README.md              # This file
```

---

## Installation (Local Development)

### 1. Prerequisites
- **Node.js** (v14+) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- **Git** (optional)

### 2. Setup Steps

```bash
# Navigate to project folder
cd magnaite-dashboard

# Install dependencies
npm install

# Copy .env template and fill in your API keys
cp .env.example .env
# Edit .env with your API tokens (see instructions below)

# Start the server
npm start
```

### 3. Open Dashboard
- **Local:** http://localhost:3000/dashboard.html
- **API health check:** http://localhost:3000/api/health
- **Manual update trigger:** POST to http://localhost:3000/api/update

---

## Getting API Keys & Tokens

### Instagram
1. Create a [Facebook App](https://developers.facebook.com/)
2. Add "Instagram Graph API" product
3. Generate access token with scopes: `instagram_business_content_publish`, `instagram_insights`
4. Add to `.env` as `INSTAGRAM_TOKEN`

### TikTok
**Note:** TikTok has limited public API. Options:
- Use **Zapier** to auto-send TikTok metrics → your dashboard
- Manual update (I provide simple form)
- TikTok For Business API (requires special approval)

### LinkedIn
1. Go to [LinkedIn Developers](https://www.linkedin.com/developers/)
2. Create app and request "Page Analytics" access
3. Generate access token
4. Add to `.env` as `LINKEDIN_TOKEN`

### YouTube
1. Create project in [Google Cloud Console](https://console.cloud.google.com/)
2. Enable YouTube Data API v3
3. Create OAuth 2.0 credentials
4. Generate access token
5. Add to `.env` as `YOUTUBE_TOKEN`

### Facebook / Meta
1. Go to [Meta Developers](https://developers.facebook.com/)
2. Create app with "Pages" product
3. Generate page access token
4. Add to `.env` as `FACEBOOK_TOKEN`

### X (Twitter)
1. Apply for [Twitter API access](https://developer.twitter.com/)
2. Create app with "Tweets & Retweets" access level
3. Generate Bearer token
4. Add to `.env` as `TWITTER_TOKEN`

### Google Ads
1. Set up [Google Ads API](https://developers.google.com/google-ads/api/docs/start)
2. Get Developer Token + Customer ID
3. Generate OAuth token
4. Add to `.env` as `GOOGLE_ADS_TOKEN` and `GOOGLE_ADS_CUSTOMER_ID`

### Google Analytics (GA4)
1. Go to [Google Analytics](https://analytics.google.com/)
2. Create OAuth 2.0 credentials in Google Cloud
3. Generate access token for your GA4 property
4. Add to `.env` as `GOOGLE_ANALYTICS_TOKEN` and `GA_PROPERTY_ID`

### Snapchat & Pinterest
**Limited API access.** Options:
- **Zapier integration:** Auto-send data to dashboard via webhook
- **Manual input:** Simple form to update followers/metrics
- **Contact support:** Request business API access

---

## Production Deployment (Recommended: Vercel)

Vercel is free and keeps your dashboard running 24/7.

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git push origin main
```

### 2. Deploy to Vercel
1. Go to [vercel.com](https://vercel.com/)
2. Click "New Project"
3. Import your GitHub repo
4. Add Environment Variables (copy from `.env`)
5. Deploy

**Your dashboard will be live at:** `https://magnaite-dashboard.vercel.app`

### 3. Alternative Platforms
- **Heroku** (free tier available)
- **Railway.app** (simple deployment)
- **AWS Lambda** (serverless)
- **Your own server** (DigitalOcean, Linode)

---

## Daily Auto-Update Schedule

The backend automatically fetches data **every day at 2 AM GST**:

```
2:00 AM → Fetch Instagram, TikTok, LinkedIn, YouTube, Facebook, X
2:05 AM → Fetch Google Ads, Google Analytics
2:10 AM → Process and store data
2:15 AM → Dashboard refreshes with new data
```

**Manual updates:** POST to `/api/update` anytime

---

## Dashboard Metrics

### Social Media Cards
- **Platform name** (Instagram, TikTok, etc.)
- **Followers/Subscribers count**
- **Engagement rate** (% change from last week)
- **Growth trend** (positive/negative indicator)

### Advertising Cards
- **Google Ads spend** (this month)
- **Cost-per-click** (CPC)
- **Cost-per-lead** (CPL)
- **Conversion rate**

### Analytics Cards
- **Website traffic** (sessions/month)
- **Bounce rate**
- **Conversion funnel** (visitors → leads → clients)
- **Top traffic sources**

### Summary Dashboard
- **Total followers** (all platforms combined)
- **Total ad spend** (month-to-date)
- **Website traffic** (this month)
- **Average cost-per-lead**

---

## Customization

### Change Update Time
Edit `server.js` line ~180:
```javascript
// Change "0 2" (2 AM) to your preferred time
cron.schedule('0 14 * * *', () => { // 2 PM daily
    fetchAllData();
});
```

### Add More Platforms
1. Create new function in `server.js`:
```javascript
async function getNewPlatformData() {
    return {
        platform: 'Platform Name',
        icon: '🎯',
        value: 0,
        label: 'Your metric',
        change: 0
    };
}
```

2. Add to `fetchAllData()` function

### Customize Colors
Edit `dashboard.html`:
```css
--primary-color: #7B5CE5; /* Purple */
--dark-bg: #252528;       /* Dark */
--accent: #FFFFFF;        /* White */
```

---

## Troubleshooting

### "Failed to load dashboard data"
- Check `.env` file — did you add all API tokens?
- Verify API tokens are not expired
- Check browser console for errors (F12)

### "Dashboard not updating"
- Restart server: `npm start`
- Check if scheduled job ran: Look for `✅ Data updated` in terminal
- Manually trigger: `curl -X POST http://localhost:3000/api/update`

### API tokens expiring
- Some tokens expire after 30-90 days
- Re-generate tokens and update `.env`
- Restart server after updating

### Port 3000 already in use
```bash
# Use different port
PORT=3001 npm start

# Then access at http://localhost:3001
```

---

## Security Notes

⚠️ **Never commit `.env` to GitHub** (contains API keys)
- ✅ `.env` is in `.gitignore`
- ✅ Always use `.env.example` template
- ✅ On production (Vercel), add env vars in dashboard settings

---

## Support & Next Steps

1. **Get API Keys:** Follow "Getting API Keys" section above
2. **Test locally:** `npm start` → http://localhost:3000
3. **Deploy to Vercel:** [vercel.com](https://vercel.com/)
4. **Share with Jehad:** `https://your-dashboard.vercel.app`
5. **Add to calendar:** 2 AM GST daily auto-update

---

## API Endpoints (for Integration)

```
GET /api/dashboard           → Full dashboard data
GET /api/platform/:name      → Single platform data (e.g., /api/platform/instagram)
GET /api/health              → Server health check
POST /api/update             → Trigger manual data fetch
```

---

## Version History
- **v1.0** (Aug 2024) — Initial release
- Auto-updates from 8+ platforms
- Magnaite branded design
- Real-time dashboard

---

**Created by:** Reem Dissoky  
**Last updated:** August 2024  
**Status:** ✅ Production Ready
