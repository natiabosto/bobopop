# bobopop landing page

A plain static website: `index.html`, `styles.css` and the pictures in `img/`. No build step, no framework.

## Before you publish
Open `index.html` and replace:
- `hello@example.com` with your email (2 places)

## Put it on Vercel
**Option A, drag and drop:** zip this folder, open vercel.com, then Add New -> Project -> deploy it (or use `vercel` CLI below).

**Option B, Vercel CLI:**
```
npm i -g vercel
cd bobopop-site
vercel          # first time: answer the questions, framework = "Other"
vercel --prod   # publish to your live address
```

**Option C, GitHub:** push this folder to a GitHub repo, then in Vercel: Add New -> Project -> import the repo.
Framework preset: "Other", build command: empty, output directory: `.` (the root).

To use your own domain (for example bobopop.com), add it in the project's Settings -> Domains.

## Preview locally
```
python3 -m http.server 8000
```
then open http://localhost:8000
