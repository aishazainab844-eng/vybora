# Vybora

**Play. Connect. Create. Earn.**

Vybora is an independent, mobile-first social and entertainment platform. It is separate from Joker Market, with its own users, database, business records and administration.

## Current build

- `index.html` — responsive mobile-first app preview
- Home, Watch, Play, Clubs, Discover, Profile and Joker Market TV sections
- Supabase email/password sign-up and sign-in wired to the Vybora project
- Profile creation and editing
- Public text community posts for signed-in users, with own-post deletion
- Public feed reads and a working sample quiz
- RLS is enabled on the profile and post tables; browser access uses a publishable key only

## Not live yet

- Photo and video uploads, vertical video feed and creator tools
- Comments, reactions, follows, clubs membership and direct messages
- Reports, blocking, moderation queue and full admin dashboard
- Joker Market campaign connection and campaign analytics UI
- Cash rewards, wallets and withdrawals

## Development order

1. Test sign-up, email confirmation, sign-in, profile and text posts on mobile.
2. Add photo uploads, comments, reactions, follows and user safety controls.
3. Build the vertical Watch feed and video storage limits.
4. Build Joker Market TV as a dedicated official channel.
5. Build Clubs, Discover and Play improvements.
6. Add business campaigns, creator tools and admin moderation.
7. Consider funded rewards only after fraud controls, funding, payment and legal checks.

## Development principles

- Keep Vybora independent from Joker Market.
- Do not mix customer data or financial records between the businesses.
- Joker Market TV is a dedicated founding-partner channel, not a merger of the businesses.
- Everyone with an account can publish permitted content; safety rules and moderation apply.
- Clearly label sponsored content.
- Never promise cash rewards unless the campaign is funded and approved.
- Build a lightweight MVP before expensive video hosting or cash-out features.

This repository is an early working build, not yet a public launch. Test authentication and posting before inviting users.

## Android install support

The site now includes a web app manifest, app icon and a service worker for caching the basic app shell. Once GitHub Pages (or another HTTPS host) serves the repository, Android Chrome can offer **Install app** or **Add to Home screen**. Offline caching only covers the app shell; account sign-in and live posts still need an internet connection.
