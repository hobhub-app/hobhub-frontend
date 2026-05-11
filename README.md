# HobHub — Frontend

HobHub is a hobby-based social networking app that connects people through shared interests. Users build a profile, list their hobbies with skill levels, browse others, save favourites, and chat in real time.

This repository is the frontend: a React + TypeScript SPA built with Vite, designed as a **mobile-first application**. It is built for iOS and Android via Capacitor — the web version is a preview only and is not optimised for desktop browsers.

**Live preview (mobile only):** https://hobhub-frontend.vercel.app/

> **Status:** Work in progress — core features are implemented, polish and additional features are planned.

## Tech Stack

| Layer | Library / Tool |
|---|---|
| UI framework | React 19 + TypeScript |
| Build tool | Vite |
| Component library | Chakra UI v3 |
| API client | Apollo Client (GraphQL) |
| Routing | React Router v7 |
| Forms | react-hook-form |
| Auth (Google) | @react-oauth/google |
| Internationalisation | i18next + react-i18next |
| Mobile | Capacitor (iOS & Android) |

## Pages

| Route | Description |
|---|---|
| `/` | Start — welcome / landing screen |
| `/login` | Email + password or Google sign-in |
| `/register` | Account creation |
| `/home` | Browse other users |
| `/messages` | Conversations list and chat view |
| `/profile` | View and edit your own profile |

## Getting Started

### Prerequisites

- Node.js 18+
- A running instance of [hobhub-backend](https://github.com/hobhub-app/hobhub-backend)

### Install & run

```bash
npm install
npm run dev
```

The dev server starts at `http://localhost:5173` by default.

### Environment Variables

Create a `.env` file in the project root:

```env
VITE_GRAPHQL_URL=http://localhost:3000/graphql
VITE_WS_URL=ws://localhost:3000
VITE_GOOGLE_CLIENT_ID=your-google-client-id
```

## Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run build:android` | Build and sync to Android via Capacitor |

## Mobile Builds

The app uses [Capacitor](https://capacitorjs.com/) to target iOS and Android.

```bash
# Build the web assets and sync to native projects
npm run build:android

# Open in Android Studio
npx cap open android

# Open in Xcode (macOS only)
npx cap open ios
```

## Project Structure

```
src/
├── assets/        Static assets
├── components/    Shared UI components
├── config/        App-level configuration (Apollo, i18n)
├── constants/     Shared constants
├── graphql/       GraphQL queries and mutations
├── hooks/         Custom React hooks
├── locales/       i18n translation files
├── pages/         Page-level components (one folder per route)
├── router/        Route definitions
├── services/      API / business logic helpers
├── theme/         Chakra UI theme overrides
├── types/         Shared TypeScript types
└── utils/         Utility functions
```

## Related

- [hobhub-backend](https://github.com/hobhub-app/hobhub-backend) — GraphQL API and database
