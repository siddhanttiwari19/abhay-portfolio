# Abhay Mishra Portfolio (Vite)

## Run locally
```
npm install
npm run dev
```
Open the URL shown (http://localhost:5173).

## Build
```
npm run build
npm run preview
```

## Deploy to Vercel
1. Push this folder to a GitHub repo:
   ```
   git init && git add . && git commit -m "portfolio"
   git branch -M main
   git remote add origin <YOUR_REPO_URL> && git push -u origin main
   ```
2. On vercel.com choose Add New > Project, import the repo.
3. Framework Preset: Vite (auto-detected). Build command `npm run build`, output directory `dist`. Click Deploy.

Or with the CLI: `npm i -g vercel && vercel --prod`.

## Edit content
Text, projects and certificates are in the data arrays inside `index.html` (PJ, CE, GA). Images live in `public/images/`; the resume PDF is `public/Abhay_Mishra_CV.pdf`.
