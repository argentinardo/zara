# AGENTS.md

## Cursor Cloud specific instructions

This is a **Zara Phone Store** — a React + TypeScript SPA (Vite) with no backend. It consumes an external REST API for phone catalog data.

### Environment variables

The app requires `VITE_API_URL` and `VITE_API_KEY` in `.env.local`. These are injected as Cloud Agent secrets. To create `.env.local` from the environment:

```bash
echo "VITE_API_URL=$VITE_API_URL" > .env.local
echo "VITE_API_KEY=$VITE_API_KEY" >> .env.local
```

The app crashes on startup without these (enforced in `src/services/http/client.ts`).

### Running the app

- `npm run dev` starts the Vite dev server (default port 5173). Use `-- --host 0.0.0.0` for external access.
- All scripts are documented in `README.md` under "Scripts".

### Testing caveats

- `npm run test:run` runs all 39 tests in a single pass. `npm run test` runs in watch mode.
- Tests use `jsdom` environment and do not require `.env.local` or the dev server running.
- Some tests emit `<search>` tag warnings in stderr — these are harmless (HTML5 `<search>` element not recognized by jsdom).

### Linting

- `npm run lint` — ESLint reports one pre-existing warning in `CartContext.tsx` (react-refresh). This is not an error.
