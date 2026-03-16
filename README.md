# 🇮🇳 भारतीय Skill & Career Finder
### Complete Setup & Deployment Guide

---

## 📁 Your Project Files

```
career-finder/
├── index.html                        ← Main website (dark theme)
├── netlify.toml                      ← Netlify config
├── netlify/
│   └── functions/
│       └── ask-claude.js             ← Secure API proxy (hides your key)
└── README.md                         ← This guide
```

---

## STEP 1 — Get Your FREE Anthropic API Key

1. Go to → **https://console.anthropic.com/**
2. Click **"Sign Up"** (free account)
3. Verify your email
4. Go to **"API Keys"** in the left menu
5. Click **"Create Key"**
6. **Copy the key** — it looks like: `sk-ant-api03-xxxxxxxxxxxxxxxx`
7. Save it somewhere safe — you'll need it in Step 4

> ⚠️ Free tier gives you $5 credit = ~5,000 student reports. Enough to test fully.

---

## STEP 2 — Upload Files to GitHub

1. Go to → **https://github.com** → Sign Up (free)
2. Click **"New Repository"**
3. Name it: `career-finder`
4. Set to **Public**
5. Click **"Create repository"**
6. Click **"uploading an existing file"**
7. Upload ALL files keeping the folder structure:
   - `index.html`
   - `netlify.toml`
   - `netlify/functions/ask-claude.js`
8. Click **"Commit changes"**

---

## STEP 3 — Deploy to Netlify (FREE)

1. Go to → **https://netlify.com** → Sign Up with GitHub (free)
2. Click **"Add new site"** → **"Import an existing project"**
3. Click **"GitHub"** → Select your `career-finder` repo
4. Build settings:
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.`
5. Click **"Deploy site"**
6. Wait ~1 minute → Your site is LIVE! 🎉
   - You get a free URL like: `https://amazing-name-123.netlify.app`

---

## STEP 4 — Add Your API Key (IMPORTANT!)

1. In Netlify dashboard → Go to your site
2. Click **"Site configuration"** → **"Environment variables"**
3. Click **"Add a variable"**
4. Key: `ANTHROPIC_API_KEY`
5. Value: `sk-ant-api03-xxxxxxxx` *(paste your key from Step 1)*
6. Click **"Save"**
7. Go to **"Deploys"** → Click **"Trigger deploy"** → **"Deploy site"**

✅ Your site now works with AI! Open on mobile and test it.

---

## STEP 5 — Your Live Website URLs

After deploying, you'll have:
- 🌐 **Website:** `https://your-site-name.netlify.app`
- 📱 **Works on mobile:** Yes! Open the URL on any phone
- 🔒 **API key hidden:** Yes! Users can't see it

### Optional: Custom Domain
- In Netlify → "Domain management" → "Add custom domain"
- Example: `www.mycareerguide.in` (buy domain from GoDaddy ~₹500/year)

---

## 💰 Cost Summary

| Service | Cost |
|---|---|
| GitHub | FREE |
| Netlify Hosting | FREE |
| Netlify Functions | FREE (125,000 calls/month) |
| Anthropic API | ~₹0.06 per student report |
| Domain (optional) | ~₹500/year |

**Total to get started: ₹0 (completely free!)**

---

## ❓ Troubleshooting

**"Failed to fetch" error?**
→ Make sure you added the API key in Step 4 and redeployed.

**"API key not configured" error?**
→ Double-check the variable name is exactly: `ANTHROPIC_API_KEY`

**Site not updating after changes?**
→ In Netlify → Deploys → "Trigger deploy"

**Works on computer but not mobile?**
→ The Netlify URL works on all devices. Make sure you're using the Netlify URL, not opening the HTML file directly.

---

## 📞 Need Help?

If you're stuck, share the exact error message and I can help you fix it!
