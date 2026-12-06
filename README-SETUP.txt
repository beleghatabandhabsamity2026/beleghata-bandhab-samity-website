BELEGHATA BANDHAB SAMITY WEBSITE — SETUP GUIDE

This is a bilingual, mobile-friendly static website with an admin editor powered by Sveltia CMS. It includes a sponsor-focused Durga Puja 2027 section, Samity history, Kali Puja heritage, photo gallery, YouTube video embeds, membership information and a sponsor enquiry form.

IMPORTANT CONTENT ACCURACY
- The Samity's 1947 journey is user-supplied.
- Kali Puja (~85 years), Durga Puja (~25 years) and the flower-garland tradition (~25 years) are presented as community/oral-history estimates, not independently verified archival facts.
- No footfall, reach, audience count, sponsor rates or unconfirmed deliverables are claimed.
- All displayed pictures are temporary demo artwork. Replace them with authentic Samity photographs before public launch.

DEPLOYMENT
1. Create a GitHub repository named: beleghata-bandhab-samity-website.
2. Upload every file and folder from this package to the repository root.
3. Open admin/config.yml and replace YOUR_GITHUB_USERNAME with the GitHub account that owns the repository.
4. Create a free Netlify account controlled by the Samity. Choose Add new project > Import an existing project > GitHub, select this repository, leave build command blank and set publish directory to . then deploy.
5. For the CMS sign-in, register a GitHub OAuth app. Set its callback URL to https://api.netlify.com/auth/done. In Netlify Project configuration > Security > OAuth, install GitHub as an authentication provider and enter the Client ID and Client Secret. Follow current Sveltia CMS documentation for the exact dashboard flow.
6. Open https://YOUR-NETLIFY-SITE.netlify.app/admin/ and sign in with the authorised GitHub account.
7. Add the custom domain beleghatabandhabsamity.in in Netlify domain settings. Copy the exact DNS records Netlify displays into GoDaddy DNS. Do this after GoDaddy .IN KYC is verified. Do not guess DNS values.
8. Enable Netlify form detection/form handling in the project settings and redeploy. Test the sponsor enquiry form. Form submissions will then appear in the Netlify dashboard.

EDITING FROM MOBILE OR LAPTOP
- Open your live website URL followed by /admin/.
- Sign in using the authorised GitHub account.
- Edit Bengali and English text, upload images, add/remove gallery rows, and paste YouTube video URLs.
- Save/publish. Netlify automatically redeploys from the GitHub repository.
- For videos, upload to YouTube and paste the video URL; do not upload large video files directly to the site. This keeps the site lighter and hosting use lower.

SECURITY / OWNERSHIP
- Keep repository and hosting under an account controlled by the Samity or a committee-designated email.
- Only grant write access to trusted editors. Do not enable public CMS registration.
- Never put passwords, GitHub tokens, OAuth secrets, Aadhaar details or OTPs into the website files or chat.

WHAT IS NOT DONE YET
This package is built and ready to deploy, but it is not yet hosted or connected to the GoDaddy domain. Account sign-in, GitHub authorisation, Netlify deployment, domain DNS changes and KYC must be completed by an authorised account holder. I cannot sign in to external accounts or complete identity verification on your behalf.

HOSTING COST
Netlify offers a free plan, subject to its current usage/credit limits and terms. Check the dashboard usage before relying on it for high-traffic event periods. The website uses compressed/static assets and YouTube embeds to reduce hosting usage.
