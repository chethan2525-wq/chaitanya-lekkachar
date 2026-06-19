# Chaitanya Lekkachar – Website

**Auditors & Tax Consultants, Bangalore**

## 🚀 How to Host on GitHub Pages (Free)

### Step 1 — Create a GitHub Account
Go to https://github.com and sign up (free).

### Step 2 — Create a New Repository
1. Click the **+** icon → **New repository**
2. Name it exactly: `chaitanya-lekkachar` (or any name you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the Website Files
1. On the repository page, click **Add file → Upload files**
2. Upload ALL files and folders:
   - `index.html`
   - `about.html`
   - `services.html`
   - `contact.html`
   - `css/` folder (with `style.css`)
   - `js/` folder (with `main.js`)
   - `images/` folder (with `logo.png`)
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** (top menu of your repository)
2. Scroll down to **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Select branch: **main** | folder: **/ (root)**
5. Click **Save**

### Step 5 — Your site is live! 🎉
GitHub will show you a URL like:
```
https://YOUR-USERNAME.github.io/chaitanya-lekkachar/
```
It takes 1–2 minutes to go live after you save.

---

## 📧 Enable the Contact Form (Optional)

The contact form uses [Formspree](https://formspree.io) — free for up to 50 submissions/month.

1. Go to https://formspree.io and sign up
2. Create a new form → copy your **Form ID** (looks like `xabcdefg`)
3. In `contact.html`, find this line:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Replace `YOUR_FORM_ID` with your actual form ID
5. Re-upload `contact.html` to GitHub

---

## 🌐 Custom Domain (Optional — ₹700/year approx)

If you want `www.chaitanyalekkachar.com` instead of the GitHub URL:
1. Buy a domain from GoDaddy / Namecheap / Google Domains
2. In GitHub Pages settings, add your custom domain
3. At your domain registrar, add a CNAME record pointing to `YOUR-USERNAME.github.io`

---

## 📁 File Structure
```
chaitanya-lekkachar/
├── index.html          ← Home page
├── about.html          ← About / Founder profile
├── services.html       ← All 7 practice areas
├── contact.html        ← Contact form + map
├── css/
│   └── style.css
├── js/
│   └── main.js
└── images/
    └── logo.png
```
