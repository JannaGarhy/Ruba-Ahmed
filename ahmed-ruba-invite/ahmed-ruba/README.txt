Ahmed & Ruba - Katb Ketab invitation (static website, no build step)

Deploy on Vercel - easiest way (no coding):
1. Create a free account at vercel.com (sign in with GitHub, Google or email).
2. Install the Vercel command line once: open a terminal and run   npm i -g vercel
   (needs Node.js from nodejs.org)
3. In the terminal, go into this folder and run   vercel --prod
   When asked: set up and deploy -> yes, project name -> ahmed-ruba, directory -> ./ , no settings to change.
4. Vercel prints your live link, e.g. https://ahmed-ruba.vercel.app

Alternative without the terminal:
1. Create a new repository on github.com and drag all files in this folder into it (Add file -> Upload files).
2. On vercel.com click Add New -> Project, import that repository, Framework preset: Other, click Deploy.

WhatsApp / Instagram link preview:
index.html points the preview image at https://ahmed-ruba.vercel.app/og.jpg.
If your final link is different (another project name or your own domain), replace
"https://ahmed-ruba.vercel.app" in the two og: lines near the top of index.html, then deploy again.
