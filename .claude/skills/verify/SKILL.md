---
name: verify
description: Prove that a change to this repo works, before you say it is done or open a pull request. Works from a fresh clone, such as a Claude Code cloud session.
---

# Verify a change

## 1. Install

```bash
npm ci
```

## 2. Run the checks

```bash
npm run lint
npm test
npm run build
```

## Run it and look

```bash
npx vite preview --port 4173   # then, in another shell: npm run smoke
```

The smoke scripts need Playwright browsers.

## Rules

- Never use production keys, databases or phone numbers here. If a check needs one, say that you skipped it.
- If a check fails, find out whether it also fails on `main`, and say so.
- Report which commands you ran and what they printed. A push to `main` goes live on Railway, so open a pull request instead.
