# Treehouse Web

Treehouse Web is the Netlify + Firebase version of the family messenger app.

## Stack

- GitHub for code storage
- Netlify for frontend hosting
- Firebase Authentication for accounts
- Firestore for families, members, messages, announcements, and invites
- Firebase Storage for future photo/video/document uploads

## Local Setup

1. Install Node.js.
2. Copy `.env.example` to `.env`.
3. Fill in your Firebase web app values.
4. Run:

```bash
npm install
npm run dev
```

## Netlify Build Settings

- Build command: `npm run build`
- Publish directory: `dist`
- Environment variables: copy every value from `.env.example` and fill it in inside Netlify.

## Firebase

Deploy rules with:

```bash
firebase deploy --only firestore:rules,storage
```

You can also paste `firestore.rules` and `storage.rules` directly into Firebase Console if you do not want to use the Firebase CLI yet.
