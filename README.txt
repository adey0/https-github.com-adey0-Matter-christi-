Mater Christi Nursery & Basic School - static website

Files
  index.html   the whole site (HTML, CSS and JavaScript in one file)
  img/         compressed photos used by the site
  favicon.svg  browser tab icon
  robots.txt   allows search engines
  vercel.json  security headers and caching for Vercel

Deploy on Vercel (no build step)
  1. Go to vercel.com and sign in.
  2. Add New > Project. To upload without GitHub, install the Vercel CLI
     (npm i -g vercel), open a terminal in this folder and run: vercel --prod
     Or push this folder to a GitHub repo and import it on Vercel.
  3. Framework Preset: Other. Build Command: leave empty. Output Directory: leave empty (root).
  4. After deploy, add your domain under Project > Settings > Domains.

Before going live
  - Replace the sample testimonials and "Name to be added" staff cards in index.html.
  - Replace the placeholder news cards with real news.
  - The staff/student login is not connected to anything yet.
  - WhatsApp enquiries go to +234 916 410 8484 (search for 2349164108484 in index.html to change it).
