<div align="center">

# 🔀 POS App Proxy

**A stable Vercel address that forwards to the Dokan POS backend.**

[![Vercel](https://img.shields.io/badge/Vercel-Rewrites-000000?logo=vercel&logoColor=white)](https://vercel.com/) [![License](https://img.shields.io/badge/License-GPL%203.0-blue)](LICENSE)

</div>

## Overview

A tiny Vercel proxy for Dokan POS. Every request is rewritten to the POS backend on Render, so shops can bookmark one clean address even if the backend host changes later.

## Features

* One rewrite rule and no server code.
* Stable shop facing address.
* Free edge hosting on Vercel.
* Easy backend switch by changing one destination.

## Built With

Vercel rewrites.

## Run Locally

```bash
vercel deploy
```

## Notes

* Change the destination in vercel.json to point at another backend.
* The backend itself lives in the POS repository.

## License

This project is licensed under the GNU General Public License version 3. See [LICENSE](LICENSE) for the full text.
