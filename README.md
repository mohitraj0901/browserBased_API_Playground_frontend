# ⚡ API Playground — Frontend

A lightweight, browser-based API testing tool — like a mini Postman, no install and no login. Built with React + Vite.

### 🔗 Live Demo
**👉 https://browser-based-api-playground-fronte-seven.vercel.app/**

Try it: open the app → enter `https://jsonplaceholder.typicode.com/posts/1` → hit **Send**.

## Features
- Send **GET / POST / PUT / PATCH / DELETE** requests
- Custom **headers**, **query params**, and **body** (JSON / form / raw)
- Color-coded **JSON viewer** with collapsible nodes + status, time & size
- **History** and **Collections** saved in localStorage (import / export)
- **Code tab** — generate cURL / fetch / axios for any request
- Dark "Silent Coder" theme

## How it works
The frontend sends every request to the **API Playground backend** (a secure CORS
proxy), which calls the target API server-side and returns a clean response — so
CORS never blocks you.

Backend URL is set in the **Backend URL** box (top-right) or in `src/App.jsx`:
```
https://browserbased-api-playground.onrender.com
```

## Tech
React · Vite · JavaScript · deployed on **Vercel**

## Run locally (optional)
```bash
npm install
npm run dev        # http://localhost:5173
```
- App: https://browser-based-api-playground-fronte-seven.vercel.app/

## Tech
React · Vite · JavaScript · deployed on Vercel
