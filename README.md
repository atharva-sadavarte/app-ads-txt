# app-ads.txt — Google AdMob Verification

This repository hosts the `app-ads.txt` file required by Google AdMob for authorized digital seller verification.

## What is app-ads.txt?

`app-ads.txt` is a text file that app developers use to identify who is authorized to sell their ad inventory. It helps prevent ad fraud by listing authorized sellers. Google AdMob requires this file to be publicly accessible via your developer website.

## Setup Instructions

### 1. Replace the Placeholder Publisher ID

Open `app-ads.txt` and replace `pub-XXXXXXXXXXXXXXXX` with your actual AdMob Publisher ID:

```
google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0
```

You can find your Publisher ID in the [AdMob console](https://admob.google.com/) under **Account → Settings → Publisher ID**.

### 2. Push to GitHub

```bash
git add .
git commit -m "Add app-ads.txt for AdMob verification"
git remote add origin https://github.com/<your-username>/app-ads-txt.git
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub.
2. Navigate to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**.
4. Set the branch to `main` and the folder to `/ (root)`.
5. Click **Save**.
6. Wait 1–2 minutes for GitHub Pages to deploy.

### 4. Verify the File is Accessible

Once GitHub Pages is live, your file will be available at:

```
https://<your-username>.github.io/app-ads-txt/app-ads.txt
```

Open this URL in your browser. You should see the raw contents of your `app-ads.txt` file.

### 5. Link in Google Play Console

1. Go to the [Google Play Console](https://play.google.com/console).
2. Navigate to your app → **Policy and programs → App content → app-ads.txt**.
3. Enter your developer website URL (e.g., `https://<your-username>.github.io/app-ads-txt`).
4. Google will crawl the URL and verify the file.

## Repository Structure

```
app-ads-txt/
├── app-ads.txt   # AdMob authorized seller entry
├── index.html    # Minimal landing page for GitHub Pages
└── README.md     # This file
```

## Notes

- **Do not** add extra content to `app-ads.txt`. It must contain only authorized seller entries.
- The file format follows the [IAB app-ads.txt specification](https://iabtechlab.com/ads-txt/).
- Google may take up to 24 hours to crawl and verify the file after you set it up.
