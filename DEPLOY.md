# Deploy ZIPIN to https://geethu.zipin.in
1. Create a GitHub repo and upload everything in this folder (index.html, CNAME, 404.html, .nojekyll).
2. Repo Settings > Pages: deploy from branch `main`, custom domain `geethu.zipin.in`.
3. At your DNS provider for zipin.in add: Type CNAME, Name `geethu`, Value `<github-username>.github.io`.
4. Wait for DNS, then enable "Enforce HTTPS".
Netlify/Cloudflare Pages: upload the folder, add custom domain `geethu.zipin.in`, create the DNS record they show.
