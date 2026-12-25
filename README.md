# 🔮 Prisma AI

<a href="https://lounge.ai/@aaronpang496"><img src="https://lounge.ai/api/badge/aaronpang496" alt="Aaron Pang on AI Lounge" height="28"></a>

A zero-backend AI coding studio, multi-provider router, and maximum-security HTML game arcade held together by free-tier APIs, paranoia, and $0.00 in server budget. 💸🔥
👉 Play with it before Cloudflare realizes what I'm doing: https://aaronpang496.github.io/Prisma/

*(Yes, this project somehow got a Secondary 1 student invited to AI Lounge. No, I still don't have a LinkedIn.)*

---

## 🤔 What Even Is This?

Prisma AI is a completely static, zero-backend AI web studio and single-file HTML game arcade living rent-free on GitHub Pages. 🏠✨
There is no login wall 🧱. There is no database 🗄️. There is no "Start your 7-day free trial (credit card required)" popup 💳. I do not want your email, I do not want your password, and I definitely cannot afford AWS. You open the URL, ask an AI to build a game, watch it generate 350 lines of questionable JavaScript, debug it in the live console, and play it right in your browser. 🎮⚡

## 🚀 Features (Allegedly)

### 1. 🤸 Extreme Free-Tier Parkour (Multi-Provider Routing)

Free AI endpoints die approximately every 14 seconds 💀. To survive, Prisma AI chains together Cloudflare Workers AI, OpenRouter, Kilo Gateway, OVHcloud AI Endpoints, Pollinations, and Puter like an illegal extension cord setup in a dorm room. 🔌⚡
• 🔄 **Automatic Fallback Chains:** If your chosen model panics, hits a rate limit, or goes out for milk, Prisma quietly tags in a backup model and stamps a `Backup model: <name>` badge on the reply (even during streamed responses) so you know who actually carried the team.
• 🏥 **Model Observatory:** Basically a live hospital heart monitor tracking model health, latency, and auto-switch status in real time.
• 🧹 **Duplicate De-Cluttering:** Automatically hides the 7 Kilo models that duplicate OpenRouter entries so you don't get choice paralysis, with a checkbox to bring them back if you enjoy scrolling.
• 🎨 **Image Generation:** Supports free Cloudflare FLUX.1 Schnell plus Puter account image models (FLUX 2 Pro, GPT Image 2.6 Flare, Gemini 3 Pro Image, etc.) with transparent credit labeling.

### 2. 🛠️ Live Studio & Console (The Blame-Assigner)

Code on one side, live preview on the other, mild regret everywhere. 👀💻
• 🖥️ **Instant Single-File Sandbox:** Renders generated HTML, CSS, and JavaScript side-by-side with Fullscreen, Restart, Open in New Tab, Copy, and one-click `.html` Download controls.
• 📟 **Built-In Studio Console:** Intercepts `console.log`, `console.info`, `console.warn`, `console.error`, and uncaught runtime crashes straight from the preview iframe.
• 🚨 **Shame Badges:** Displays live red and orange error/warning counters right in the Studio header so you can watch `Uncaught TypeError: Cannot read properties of undefined` happen in 4K without opening Chrome DevTools. Includes a Clear button to erase your mistakes and pretend it worked on the first try. 🙈

### 3. 🛡️ The Paranoid Community Game Library

Want to publish a single-file HTML game (or snapshot a public webpage) so others can play and remix it? Awesome. 🎉 Want to sneak in an XSS payload, mine crypto, or steal someone's clipboard? Straight to jail. 🚔🚨
• 💂 **The Cloudflare Worker Bouncer:** Every submission (up to 1.5 MB, max 4 submissions per 10 minutes) has to survive a ruthless automated security scanner before being stored as plain text (`.html.txt`) and indexed in `community.json`.
• 🚫 **Confiscated at the Door:**
	• 🌐 All network requests (`fetch`, XHR, WebSockets, beacons)
	• 💣 Dynamic code execution (`eval`, string-built functions)
	• 🕵️ Browser snooping (reading parent DOM, cookies, clipboard, geolocation, camera, microphone, or screen)
	• 📎 External embeds (iframes, plugins, external media/tracking pixels, redirects, pop-ups)
	• 🔑 Local relative files (`game.js`, `style.css`), unencrypted `http://` links, private IP ranges, and anything resembling an API key or private key.
• ✅ **Allowed Inside the Padded Cell:** Pure inline HTML, CSS, and JS, `localStorage`, `data:` URIs for images/audio, and 5 heavily vetted CDNs (cdnjs, jsDelivr, unpkg, Tailwind CSS, and Google Fonts). Community games run locked down with zero internet access. 🔒

### 4. 🧠 Local-First Memory (Until You Clear Your Cache)

Because there is no backend database, 100% of your workspace—chats, custom memory, welcome questions, remixes, and provider settings—lives inside your browser's `localStorage`. 💾
• 📦 **JSON Backup & Restore:** Includes one-click Download Backup and Restore Backup in Settings (explicitly excluding sign-in tokens and caches) so you can export your entire digital life before one accidental `Ctrl+Shift+Delete` sends your projects to the shadow realm. 👻

## ⚠️ Known "Features" (Do Not Open an Issue For These)

• 🌐 **Frontend-Only Execution:** The live preview executes browser-native HTML, CSS, and JavaScript. If you ask it to execute Python, Rust, or a PostgreSQL database inside a static GitHub Pages tab, it will write the code and stare at you blankly.
• 📱 **Zero Cloud Sync:** Your phone and your laptop are complete strangers. Transfer your `.json` backup file manually like it's 2009.
• 🕹️ **Strict Sandbox Physics:** Community games cannot talk to external servers—if your game needs a multiplayer backend, make it local 2-player on one keyboard like the golden age of Flash games.
• 🎲 **No Uptime Guarantee:** If Cloudflare, OpenRouter, and Kilo all go down at the exact same time, close the tab and go outside. 🌳☀️

## 🧰 Tech Stack

• 🎨 **Frontend:** Vanilla HTML5, CSS3, JavaScript, and pure audacity (GitHub Pages)
• 🛡️ **Security Bouncer & Submission Worker:** Cloudflare Workers + GitHub API (`community.json` / `.html.txt`)
• 🤖 **Intelligence:** 40+ free and credit-based models trench-coated together to look like an enterprise SaaS product
