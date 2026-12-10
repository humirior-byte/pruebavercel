# Export architecture
- Serve the existing storefront from public and keep private payment and panel logic in Vercel Node functions; this preserves the independent static experience without exposing credentials.
- Persist payment credentials only in encrypted Vercel production environment variables, then request a production redeployment; this supports a token panel without a database.
- Authenticate the panel with signed HttpOnly cookies and verify the production origin on writes; this prevents unauthenticated and cross-site credential changes.
- Calculate checkout items from the private bundled price catalog and reject sold-out products; browser-supplied totals are untrusted.
- Treat deployment readiness and payment approval as separate states; a completed deployment or return URL never proves a payment.
