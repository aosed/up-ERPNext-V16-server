# ERPNext V16 Server Wizard

An Arabic (RTL) interactive web guide that walks you, phase by phase, through turning an Ubuntu laptop into a self-hosted **ERPNext V16** server — with copy-to-clipboard terminal commands, per-step explanations, and an overall progress indicator. It also includes a post-install guide for adding employees and assigning roles inside ERPNext.

The problem it solves: installing ERPNext by hand means following a long, order-sensitive sequence (network fixes, MariaDB tuning, Bench, site creation, PDF engine, production setup, hardening). This wizard turns that sequence into a checklist you can follow on a second screen while you run the commands on the target machine.

## The 9 phases

1. **Network repair and system update** — DNS fix, disabling the CD-ROM apt source, base packages
2. **Node.js and Yarn** installation
3. **MariaDB setup** — securing the server and applying ERPNext's `50-erpnext.cnf` tuning
4. **Bench and ERPNext V16** — Frappe Bench, site creation, installing ERPNext and HRMS (version-16 branches)
5. **PDF print engine** — wkhtmltox package
6. **Production stability** — production mode, firewall rules, 4 GB swap file
7. **Final laptop settings** — ignore lid-close suspend, finding the LAN IP
8. **Updates and maintenance** — backup first, code update, migrate, cache cleanup
9. **Final operational touches** — Fail2Ban and hardware recommendations

Plus a separate **employee and permissions guide** (adding users, setting passwords, assigning roles) for after the system is live.

## Features

- Step-by-step phases with one-click **copy** buttons for every command
- Mark steps complete and see overall progress as a percentage
- Arabic RTL interface with explanations written for a first-time installer

## Stack

- React 19 · TypeScript · Vite 6
- Tailwind CSS 4 · lucide-react icons · motion animations
- Single-page app; all guide content lives in `src/App.tsx`

## Run locally

Requires Node.js:

```bash
npm install
npm run dev      # Vite dev server on port 3000
npm run build    # production build into dist/
npm run lint     # TypeScript type check (tsc --noEmit)
```

No API key is needed to run the guide itself: the source under `src/` makes no AI or network calls. (`.env.example` still lists `GEMINI_API_KEY` and `APP_URL` from the original app template; the wizard does not use them.)

## Known limitations — read before following the guide

- **It does not execute anything.** There is no backend and no connection to your server; the wizard only displays commands for you to copy and run yourself. Review every `sudo` command before running it.
- **Progress is not saved.** Completion state lives in memory only and resets on page reload.
- **Version-specific steps:** commands target an Ubuntu laptop setup (for example Node.js 18 from NodeSource and a wkhtmltox build for Ubuntu 22.04 "jammy"). Check current Frappe/ERPNext requirements before reusing them on a different release.
- The guide content is a single large component (`src/App.tsx`, ~750 lines); there are no automated tests.
