Nitin Portfolio — Deploy Guide
================================

Files:
- index.html  (single-page website)
- resume.pdf  (your ATS-friendly resume)
- assets/favicon.svg

Quick Deploy Options:
1) Netlify
   - Drag the folder 'nitin-portfolio' into Netlify Drop: https://app.netlify.com/drop
   - OR create a new site from Git, select your repo, and deploy.
   - Forms: The contact form is Netlify-ready (data-netlify="true").

2) GitHub Pages
   - Create a new repo (e.g., nitin-portfolio).
   - Upload these files to the repo root.
   - Settings → Pages → Source: Deploy from Branch (main), Folder: /root.
   - Your site will be live at: https://<your-username>.github.io/nitin-portfolio/

3) Cloudflare Pages / Vercel
   - Create a new project and connect your repo. No build step needed.

Update Your Links:
- In index.html, update the og:url to your actual domain once live.
- Replace the LinkedIn URL if needed.
- If resume.pdf is missing, place your PDF into this folder with the exact name 'resume.pdf'.

Customization:
- All content comes from your latest ATS resume.
- Style uses Tailwind CDN for fast launch. For production bundling, you can later switch to a build setup.

Last updated: 2025-08-31
