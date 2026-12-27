# Set up EduCRM

How to run EduCRM on your own computer and deploy it. To just try it, use the live demo: https://educrm-arnav-bansal.vercel.app/

- [What you need](#what-you-need)
- [Run it on your computer](#run-it-on-your-computer)
- [Demo accounts](#demo-accounts)
- [Environment variables](#environment-variables)
- [npm commands](#npm-commands)
- [Common problems](#common-problems)
- [Deploy on Vercel with Neon](#deploy-on-vercel-with-neon)

## What you need

| App | Version | Link |
|---|---|---|
| Node.js | 22 or newer (includes npm) | https://nodejs.org/en/download |
| Git | Any recent version | https://git-scm.com/downloads |
| Docker Desktop | Any recent version. Runs the local Postgres database | https://www.docker.com/products/docker-desktop/ |
| A browser | Current Chrome, Edge, Firefox or Safari | |

No Docker? Use a free Neon database instead (https://neon.tech): create a project and use its connection string as `DATABASE_URL` in step 4.

A Groq API key is optional (https://console.groq.com/keys). Without it, "Draft reply" uses built-in rules instead of AI.

## Run it on your computer

These commands work in Terminal (macOS, Linux), PowerShell and Command Prompt (Windows).

**1. Get the code**

```bash
git clone https://github.com/ArnavBansal09/EDUCRM.git
cd EDUCRM
```

**2. Install packages**

```bash
npm install
```

**3. Create your settings file**

macOS and Linux:

```bash
cp .env.example .env.local
```

Windows (PowerShell or Command Prompt):

```bash
copy .env.example .env.local
```

**4. Fill in `.env.local`**

Open `.env.local` in any text editor.

- `DATABASE_URL`: for the Docker database in step 5, use
  `postgres://postgres:localdev@localhost:54329/educrm`
  (or paste your Neon connection string).
- `CONTACT_ENC_KEY`, `CONTACT_HASH_KEY`, `SESSION_SECRET`, `GATEWAY_APP_SECRET`: each needs its own random value. Run this once per variable and paste the output:

  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
  ```

- `DEMO_PASSWORD`: any password. Every demo account signs in with it.
- `REVIEWER_MODE`: leave as `true` on your computer.
- `REVIEWER_CODE`: any word or phrase. You type it once to register your browser.
- `GROQ_API_KEY`: optional; leave empty if you don't have one.

Keep the same `CONTACT_ENC_KEY` and `CONTACT_HASH_KEY` after seeding. Contacts are encrypted with them, so changing them means seeding again.

**5. Start the database** (skip if you use Neon)

Open Docker Desktop and wait until it says it is running. Then:

```bash
npm run db:local
```

This starts a Postgres 16 container called `educrm-pg` on port 54329. Running it again later restarts the same container.

**6. Create the tables and the sample data**

```bash
npm run migrate
npm run seed
```

The seed writes 480 synthetic students, the staff accounts and about 3,500 messages. It takes up to a minute.

**7. Start the app**

```bash
npm run dev
```

**8. Open it**

Go to http://localhost:3000.

**9. Sign in and register the browser**

1. Sign in with `priya@example.com` and your `DEMO_PASSWORD`.
2. The app asks you to register this browser. Enter your `REVIEWER_CODE` and a name for the browser, such as "My laptop".
3. Your desk opens. On `localhost` you count as inside the office.

To see the student side, open http://localhost:3000/phone in another window. It's a simulated phone: send a WhatsApp as a student and watch it arrive on the desk.

For a production build instead of the dev server: `npm run build`, then `npm start`.

## Demo accounts

All accounts use the `DEMO_PASSWORD` you set.

| Role | Email | What they see |
|---|---|---|
| Counsellor | priya@example.com | Their own students. Priya owns the six demo students on `/phone` |
| Counsellor | rahul@, nisha@, imran@, kavya@, aditya@example.com | Their own students |
| Team lead | arjun@example.com, kavita@example.com | Their team's students, team workload, pipeline, analytics |
| Manager | sunil@example.com | Everyone, devices, networks, overview, register |

## Environment variables

| Variable | Needed | What it is |
|---|---|---|
| `DATABASE_URL` | Yes | Postgres connection string. Local Docker or Neon (pooled) |
| `CONTACT_ENC_KEY` | Yes | 32 random bytes, base64. Encrypts phone numbers and emails (AES-256-GCM) |
| `CONTACT_HASH_KEY` | Yes | 32 random bytes, base64. Keyed hash used to match a contact without decrypting it |
| `SESSION_SECRET` | Yes | Random value. Signs session tokens |
| `GATEWAY_APP_SECRET` | Yes | Random value. Signs the simulated provider webhooks |
| `DEMO_PASSWORD` | Yes | Password for every synthetic staff account |
| `REVIEWER_MODE` | Yes | `true` lets people register their own browser and network with the code. `false` in real use: a manager approves each browser |
| `REVIEWER_CODE` | When `REVIEWER_MODE=true` | The code for registering a browser or network |
| `GROQ_API_KEY` | No | Turns on AI summaries and draft replies |
| `TEST_DATABASE_URL` | No | Database for `npm test`. Defaults to the Docker one on port 54329. Tests refuse a neon.tech address |

## npm commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the app in development mode at http://localhost:3000 |
| `npm run build` | Build for production |
| `npm start` | Run the production build |
| `npm run db:local` | Start (or create) the local Postgres container `educrm-pg` |
| `npm run migrate` | Apply the SQL files in `db/` that haven't run yet |
| `npm run seed` | Replace the sample data. The access register is never deleted |
| `npm test` | Run all tests against the local Docker database |
| `npm run typecheck` | Check TypeScript types |
| `npm run migrate:local`, `npm run seed:local` | macOS and Linux only: same as above, but read `.env.development.local` first, so you can keep a local database URL there and a Neon one in `.env.local` |

## Common problems

| Problem | Fix |
|---|---|
| `npm run db:local` says Docker isn't running, or "Cannot connect to the Docker daemon" | Open Docker Desktop, wait until it shows "running", then run the command again |
| Port 54329 is already in use | Something else holds the port. Stop it, or remove the old container with `docker rm -f educrm-pg` and run `npm run db:local` again |
| Port 3000 is already in use | Run on another port: `npm run dev -- -p 3001` and open http://localhost:3001 |
| `migrate` or `seed` fails with `ECONNREFUSED`, or the app says "Can't reach the database" | Check `DATABASE_URL` in `.env.local`. For Docker it must be `postgres://postgres:localdev@localhost:54329/educrm` and the container must be running (`docker ps`). For Neon, use the pooled string including `?sslmode=require` |
| Sign-in works but the screen says you are outside the office | The app only counts `localhost` as the office. Open http://localhost:3000, not your network IP. From another device, enter the reviewer code on that screen: it adds your current network |
| Forgotten reviewer code | It is `REVIEWER_CODE` in `.env.local` (on Vercel, in the project's environment variables). Change it there and restart the app |
| Wrong password five times | That account is locked from your network for 10 minutes |
| "Too many students opened" lock | Opening more than 30 students in 10 minutes locks the session. Sign out and in again |

## Deploy on Vercel with Neon

1. Create a free project at https://neon.tech and copy the **pooled** connection string.
2. Put that string in `DATABASE_URL` in your local `.env.local`, with the other values filled in, and run:

   ```bash
   npm run migrate
   npm run seed
   ```

3. At https://vercel.com, import the GitHub repository. Framework: Next.js (detected).
4. In the project's Settings, Environment Variables, add every variable from the table above with the **same values** as your `.env.local`. The contact keys must match the ones used to seed.
5. Deploy. `vercel.json` places the functions in Singapore (`sin1`) to sit near an Indian office.
6. Open the site, sign in, and register the browser with the reviewer code. In real use, set `REVIEWER_MODE=false` and add the office's real networks.
