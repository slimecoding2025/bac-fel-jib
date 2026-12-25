# Bac Fel Jib AI

AI study assistant for Tunisian Baccalauréat students: methodology, essay writing, philosophy and comprehension, across several subjects.

**Live:** https://bac-fel-jib.vercel.app

## Stack

React, TypeScript, Vite, Tailwind CSS, Framer Motion, OpenRouter.

## Run

```bash
npm install
npm run dev
```

The chat goes through the serverless function `api/chat.js`, so run it locally with `vercel dev`. Copy `.env.example` to `.env` and set `OPENROUTER_API_KEY`.

## Status

Premium payment (Flouci) is not active: the app is free, and the files in `api/flouci/` are placeholders for later.
