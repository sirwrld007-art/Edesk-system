Edesk - Full Deploy Package
===========================

WHAT'S INSIDE
- edesk-backend/    -> Node/Express backend scaffold (auth, requests, payments)
- edesk-frontend/   -> React single-file prototype (App.jsx) using Tailwind classes
- .env.example      -> Example environment variables
- README.txt        -> This file

HOW TO USE (Quick)
1) Backend
   - cd edesk-backend
   - cp .env.example .env   # edit .env with your credentials
   - npm install
   - npm run dev
   NOTE: You need MongoDB running and Node v16+.

2) Frontend (development)
   - cd edesk-frontend
   - npm install
   - npm start

PRODUCTION DEPLOY
- Recommended: Deploy backend to Render / DigitalOcean App / Heroku.
- Deploy frontend to Vercel / Netlify.
- Use S3 or DigitalOcean Spaces for file storage in production.
- Obtain Safaricom Daraja credentials and set MPESA_* env vars.

SECURITY
- Do NOT commit .env with secrets to public repos.
- Replace local file storage with S3 before going live.

SUPPORT
If you want me to deploy the app for you (connect domain edesk.co.ke, configure SSL, and hook up M-Pesa), reply here and provide:
 - Hosting control panel login OR
 - Temporary SFTP credentials OR
 - Domain registrar access (or let me recommend affordable Kenyan hosts)
I will give instructions for secure ways to share credentials.
