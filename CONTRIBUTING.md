# Contributing to Surge

Thank you for your interest in contributing to **Surge** — an open-source digital transit platform for Lagos waterways.

## Prerequisites

- **Node.js** (v18.17.0 or later recommended)
- **npm** (this repository uses `package-lock.json`)

## Local Development Setup

1. Fork this repository on GitHub and clone your fork:
   ```bash
   git clone https://github.com/<your-username>/Surge.git
   cd Surge
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

From `package.json`:

- `npm run dev` — Start the Next.js development server (`next dev`)
- `npm run build` — Create a production build (`next build`)
- `npm run start` — Start the production server (`next start`)
- `npm run lint` — Run Next.js ESLint checks (`next lint`)

Before opening a pull request, please ensure `npm run lint` and `npm run build` pass without errors.

## Submitting Issues & Pull Requests

- **Issues**: Check existing issues first. For bugs, include steps to reproduce and browser/device details. For larger features or architectural changes, open an issue to discuss the approach first.
- **Pull Requests**:
  1. Create a focused branch from `main` (e.g., `feat/offline-tickets` or `fix/route-search`).
  2. Keep changes clear, typed (TypeScript), and scoped to the task.
  3. Open a pull request describing what changed and how you tested it.

## Priority Contribution Areas

Contributions are especially welcome in the following areas:

- **Backend APIs & Transit Feeds**: Open APIs and standardized transit feeds (e.g., GTFS / GTFS-RT) for ferry schedules and live vessel positions.
- **Offline-First PWA Support**: Caching schedules, QR boarding passes, and SOS fallback workflows for low-bandwidth environments.
- **Automated Testing**: Unit, integration, and end-to-end test suites for booking, QR scanning, and safety flows.
- **Accessibility & UX**: Keyboard navigation, screen-reader labels, color contrast, and mobile responsiveness.

## License

By contributing to Surge, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
