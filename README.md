# My Fractional Recruiter
Static site (styles are inside index.html; images and video are in assets/). No build step, no dependencies.

Preview: open `index.html` in a browser.

## Push to GitHub
Create an empty repository on github.com, then in this folder:

    git init
    git add .
    git commit -m "Initial site"
    git branch -M main
    git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
    git push -u origin main

## Deploy on Vercel
Vercel > Add New > Project > import the repository.
Framework Preset: Other. Leave build settings empty, then Deploy.
Add your domain under Project > Settings > Domains.
