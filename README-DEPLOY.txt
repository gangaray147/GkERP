GkERP-Pro verification update

Upload the contents of this ZIP to the SAME Netlify site: gkerp-pro.netlify.app (do not deploy to a new site).
1. Homepage: / (public). ERP: /app.html (existing functions preserved). Privacy: /privacy-policy/ (public).
2. Before Google verification, edit privacy-policy/index.html to replace the operator contact placeholder with a REAL support email and business identity; verify all statements match actual practices.
3. Verify https://gkerp-pro.netlify.app/ ownership in Google Search Console using an available method (Netlify DNS or Google HTML verification file). Wait 24 hours as Google requested.
4. Google Cloud Console OAuth consent branding: app name GkERP-Pro, homepage https://gkerp-pro.netlify.app/, privacy policy https://gkerp-pro.netlify.app/privacy-policy/. Configure authorized JavaScript origin https://gkerp-pro.netlify.app for the relevant OAuth client.
5. Test public homepage, privacy policy, /app.html login, Google Drive authorization and PWA installation. Google verification approval is not guaranteed.
6. SECURITY: Original ERP contains hard-coded demo credentials, quick admin demo access, and client-side password storage. Do not use with real sensitive business data until secure authentication is implemented. These original features were NOT removed.
7. Data in browser localStorage is same-origin; switching from / to /app.html on the same Netlify domain should retain it. Make a JSON backup before deployment.
