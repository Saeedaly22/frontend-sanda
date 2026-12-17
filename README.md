# Sanda — Frontend

React and TypeScript single-page application for the Sanda jobs and workforce platform.

This repository contains the client-side application. It is not the VMware-based private-cloud lab; that infrastructure lab is a separate project.

## Application Areas

The current application routes and source structure include:

- Authentication: registration, login, email verification, OTP, and password recovery.
- Jobs: browse jobs, view details, post and edit jobs, manage employer listings, and review applicants.
- Worker workflows: assigned jobs, job details, and QR-based attendance flows.
- Platform features: profiles, chat, notifications, ratings, wallet, and account verification.
- Administration: user, job, report, wallet, and chat-management screens.

Availability of an individual screen does not imply that every backend integration is deployed or production-tested.

## Tech Stack

- React, TypeScript, and Vite
- React Router
- TanStack Query and Axios
- Tailwind CSS and shadcn/ui-style components
- Socket.IO client
- Vitest, Testing Library, and Playwright configuration

## Requirements

- Node.js 20 or later
- npm

## Local Development

```bash
git clone https://github.com/Saeedaly22/frontend-sanda.git
cd frontend-sanda
npm ci
cp .env.example .env
```

Set the API and WebSocket endpoints in `.env`, then run:

```bash
npm run dev
```

The application reads these Vite environment variables:

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Backend API base URL |
| `VITE_WS_URL` | WebSocket server URL |

Use the appropriate development or staging endpoints for your environment. Values prefixed with `VITE_` are bundled into browser-side code and must never contain passwords, private keys, or server-side secrets.

## Quality Checks

```bash
npm run lint
npm test
npm run build
```

GitHub Actions runs linting, tests, and a production build on pushes and pull requests targeting `main` or `master`.

## Repository Notes

- Keep local environment files out of commits. Use `.env.example` as the template.
- Do not commit credentials, private API keys, or production secrets.
- Configure the backend separately; this repository contains the frontend application.
