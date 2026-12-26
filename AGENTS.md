# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this repository is

- An older Docusaurus 2 (beta) version of the Hackers Hub site. The current site is https://hackers-hub.com/, runs on WordPress, and is not built from this code.
- The code was based on the WebdriverIO documentation site. Many files in `docs/` and `blog/` are about WebdriverIO, so do not use them as facts about Hackers Hub.
- `skills/hackers-hub/SKILL.md` is current. It explains how to search and read the live guides.

## Finding Hackers Hub content

Use the live site, not the files here:

- MCP server: `https://hackers-hub.com/mcp` (tools `search_posts` and `get_post`)
- Search: `GET https://hackers-hub.com/wp-json/hackers-hub/v1/search?q=nmap&limit=5`
- One guide: `GET https://hackers-hub.com/wp-json/hackers-hub/v1/posts/{slug}`
- OpenAPI file: https://hackers-hub.com/openapi.json
- Site index for AI tools: https://hackers-hub.com/llms.txt

## Working on the old site

- Install: `npm install`
- Run locally: `npm start`
- Build: `npm run build`
- Settings are in `docusaurus.config.js`, pages in `src/pages/`, and guides in `docs/`.
- The dependencies are old beta versions and may not install on a current Node.js release.

## Rules

- Link to `https://hackers-hub.com/`, not to `hackers-hub.vercel.app` or `hackers-hub.netlify.app`.
- Do not link to `/courses`, `/shop` or `/blog` on hackers-hub.com. Those pages do not exist.
- Keep the `LICENSE-MIT` file and its copyright notice.
- Hacking examples must be for systems the reader owns or has written permission to test.
