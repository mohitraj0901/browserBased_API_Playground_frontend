# API Playground — Frontend (React + Vite)

The real polished UI for the API Playground. Talks to the backend proxy.

## Run locally
```bash
npm install
npm run dev
```

## Backend connection
The backend URL is set in `src/App.jsx` (DEFAULT_BASE) and can also be changed
live from the "Backend URL" box in the top-right of the app:
```
https://browserbased-api-playground.onrender.com
```

## Deploy on Vercel
1. Push this folder to a GitHub repo.
2. vercel.com → Add New → Project → pick the repo.
3. Vercel auto-detects Vite. Framework: Vite, Build: `npm run build`, Output: `dist`.
4. Deploy → you get a live URL.

That's it — this replaces the old test-client deployment.
