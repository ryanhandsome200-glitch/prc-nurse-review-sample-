# PRC Nurse Review — Standalone Web App

A standalone web application that implements the project scope and functional requirements from the PRC Nurse Review App proposal.

## How to run

1. Open `index.html` in a modern web browser (Chrome, Firefox, Edge, Safari), or
2. Serve the folder with any static file server (e.g. `npx serve .`) and open the URL shown.

No backend or database is required; all data is stored in the browser’s **localStorage**.

## Features (from proposal)

- **User management** — Registration (email, password, name), login/logout, view and update profile.
- **Subscription & paywall** — Subscription plans (Monthly, Quarterly, Annual); unsubscribed users see limited content and a paywall. Payment integration (GCash, PayMaya, bank) is noted in the UI for future setup.
- **Referral code system** — Each user gets a unique referral code; new users can enter a code when registering; the app tracks who referred whom; referrers get 7 days extended access when someone they referred subscribes.
- **Review content** — PRC-style modules (Fundamentals, Maternal & Child, Community, Medical-Surgical, Psychiatric, Quizzes, Mock exams). Access is gated by subscription.
- **Responsive** — Works on desktop and mobile browsers.

## File structure (all files in root folder)

- `index.html` — Entry point and all app screens (auth, dashboard, content, subscription, referral, profile).
- `app.css` — Styles (dark theme, responsive layout).
- `app.js` — Logic: auth, subscriptions, referrals, content gating, localStorage persistence.

## Data (localStorage)

- `prc_users` — User accounts and referral codes.
- `prc_subscriptions` — Active subscriptions per user.
- `prc_session` — Current logged-in user.

Clear site data or localStorage for this origin to reset the app.
