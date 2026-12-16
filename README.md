# POS App Proxy

## What is this project for?

This is a tiny Vercel proxy for the [Dokan POS](https://github.com/I-am-Nibir/POS) app. It forwards every request to the POS backend running on Render, so the shop-facing app can live on a clean Vercel domain while the actual server runs elsewhere.

## Why it's good

- **Stable address for shops** — staff bookmark one Vercel URL that never changes, even if the backend host or its URL changes later.
- **Zero maintenance** — a single `vercel.json` rewrite rule; there is no code to run, patch, or keep alive.
- **Free to host** — it runs entirely on Vercel's edge rewrites, so it adds no server cost on top of the backend.

## How it works

`vercel.json` rewrites all paths (`/(.*)`) to the Dokan POS backend on Render, preserving the path. To point it at a different backend, change the `destination` URL and redeploy.
