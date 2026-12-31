# Joel Guilarte — Personal Website

A single-page personal site built with React 18, TypeScript and Vite, and hosted on Firebase Hosting.

## Getting started

Use Node 24, the version CI runs.

```bash
npm ci
npm run dev
```

The dev server runs at http://localhost:5173. No environment variables are needed.

## Scripts

| Command           | What it does                                   |
| ----------------- | ---------------------------------------------- |
| `npm run dev`     | Start the dev server                           |
| `npm run build`   | Build for production into `dist/web`           |
| `npm run preview` | Serve the production build locally (port 4173) |
| `npm test`        | Run the tests once with Vitest                 |
| `npm run lint`    | Lint `src` with ESLint                         |
| `npm run format`  | Format the repo with Prettier                  |

`npm ci` also installs a Husky pre-commit hook, which formats staged files in `src` and runs the linter.

## Project layout

- `src/main.tsx`: React entry point
- `src/App.tsx`: page shell and section navigation
- `src/components/`: page sections and navigation
- `src/styles.scss`, `src/styles/`: styles
- `src/assets/`: static files
- `vite.config.ts`: Vite and Vitest config
- `firebase.json`: Firebase Hosting config

## Deployment

GitHub Actions builds, lints and tests every pull request and every push to `main`. When that passes:

- **Pull requests** deploy to a Firebase preview channel.
- **`main`** deploys to the live site.

Both deploys use the `FIREBASE_SERVICE_ACCOUNT_PERSONAL_APP_395017` repository secret.

To deploy by hand, sign in with `npx firebase-tools login`, then run:

```bash
npm run build
npx firebase-tools deploy --only hosting --project personal-app-395017
```

## Dependency updates

Dependabot opens grouped pull requests each week. It skips routine major versions, so upgrade those by hand when needed.
