<p><img src="public/logo.svg" alt="EduCRM" height="40"></p>

EduCRM is an admissions CRM for an Indian business school. Counsellors answer students on WhatsApp, SMS, email, calls, video, web chat and walk-ins from one desk.
Student phone numbers and emails stay sealed: staff never see them, and student data opens only on registered office browsers on the office network.
Every record opened is written to a tamper-evident register, and students can see who opened their details and stop all contact.

**Live demo:** https://educrm-arnav-bansal.vercel.app/

The demo runs on free plans (Vercel Hobby and Neon Free). After a quiet spell the database sleeps, so the first page can take a few seconds and shows a "waking up" note. All student data is synthetic. Reviewer sign-in details are in the submission form, never in this repository.

## Try it

You need the demo password and the reviewer code from the submission form.

1. Open https://educrm-arnav-bansal.vercel.app/ and sign in as `priya@example.com` (counsellor).
2. Register this browser with the reviewer code. Your desk opens.
3. Open `/phone` in another window and send a WhatsApp as Aarav. It arrives on the desk with any phone number sealed.
4. Reply from the desk. The reply shows up on the phone.
5. Press **Leave office**. Student data closes. Press **Return to office** to come back.
6. Open **Break-in test** and press **Run all 8**. Every attack should be refused.

Other roles, same password: `arjun@example.com` (team lead) and `sunil@example.com` (manager).

To run it on your computer or deploy your own copy, see [SETUP.md](SETUP.md).

## Folder layout

```
src/
  app/            Pages and API routes (Next.js App Router)
    (office)/     Staff screens: desk, students, pipeline, follow-ups, walk-in, team, overview, analytics, register
    api/office/   Staff API. Every route goes through the six checks
    api/gateway/  Signed webhook for messages from the (simulated) providers
    api/auth/     Sign-in, browser registration, reviewer network
    phone/        Simulated student phone
    receipt/      Student's access receipt
    enquire/      Public enquiry form and web chat
  components/     React components
  lib/            Server logic: gate, sessions, sealing, gateway, register, AI
  proxy.ts        Security headers and content security policy
db/               SQL migrations, applied in order
scripts/          migrate and seed
tests/            Vitest unit and integration tests
public/           Logo and app icons
docs/             Security note, tech stack brief, cost per user
```

## Architecture

```mermaid
flowchart LR
  subgraph Office["Office browser"]
    Desk["Staff screens<br/>(desk, lists, analytics)"]
    Key["Device key<br/>(non-exportable)"]
  end
  subgraph Student["Student side"]
    Phone["/phone<br/>(simulated WhatsApp, SMS,<br/>email, calls, video)"]
    Form["/enquire<br/>(form and web chat)"]
    Receipt["/receipt<br/>(who opened my details)"]
  end
  subgraph App["Next.js on Vercel"]
    Gate["Office gate<br/>session, device, signature,<br/>network, role, register"]
    Gateway["Gateway<br/>signed webhooks, sealing"]
    AI["AI assist<br/>(names and contacts removed)"]
  end
  DB[("Postgres<br/>(Neon or Docker)<br/>encrypted contacts,<br/>hash-chained register")]
  Groq["Groq<br/>openai/gpt-oss-120b"]

  Desk -- "signed request" --> Gate
  Key -. signs .-> Desk
  Phone -- "signed webhook" --> Gateway
  Form --> Gateway
  Receipt --> DB
  Gate --> DB
  Gateway --> DB
  Gate --> AI
  AI -. optional .-> Groq
```

## Main features

- **One desk for every channel.** WhatsApp, SMS, email, calls, video, web chat, enquiry form and walk-ins land in one timeline per student, matched by sealed contact.
- **Reply rules.** Waiting time and reply-due on every student, quiet hours (9 PM to 9 AM IST), the WhatsApp 24-hour template rule, SMS by template only, a required call outcome after every call.
- **Pipeline** with stages, lost reasons and stage history. **Follow-ups** page with Today, Overdue, This week and Done.
- **Details panel:** source, interest, documents checklist (no uploads), internal notes that are never sent, follow-ups.
- **Team lead:** unassigned students with a suggested counsellor, workload, reassigning with a reason.
- **Manager:** overview, devices and networks, the access register with a chain check.
- **Analytics** in SQL over live data: funnel, sources, reply times, counsellor results.
- **Student access receipt:** a student sees which staff opened their record and why, and can stop all contact.
- **AI assist** (optional): a summary, next step and draft reply, in the student's language, only when a counsellor clicks.
- **Reviewer mode** for shared demos: register a browser with a code, reset a demo student from `/phone`, and sample data that stays fresh.

## Security model

Every staff request passes six checks on the server, in this order:

1. **Signed in.** The session is live and not locked.
2. **Registered browser.** The browser holds a private key that the page can't export. A stolen password or copied cookie fails elsewhere.
3. **Signed request.** Each request is signed, expires after 2 minutes and works once.
4. **Office network.** The caller's IP must be in a registered office network (IPv6 by /64).
5. **Role.** Counsellors reach their own students, leads their team, managers everyone. Out-of-scope records answer 404.
6. **Recorded.** Allowed and refused actions go into the access register.

Other protections:

- Phone numbers and emails are encrypted at rest (AES-256-GCM). The API only returns masked forms such as `••••• ••210`. There is no reveal button for any role. Numbers and emails typed in messages are sealed before saving, and staff can't send them.
- No export. Lists stop at 25 rows. Opening more than 30 students in 10 minutes locks the session and alerts the team lead.
- The register is append-only (database triggers refuse UPDATE, DELETE and TRUNCATE) and each entry is hash-chained to the one before.
- AI prompts never contain names, phone numbers or emails, and AI output with contact details is thrown away.
- Security headers and a strict content security policy on every page.

Honest limits:

- Nothing stops someone photographing a screen. A name and time watermark helps trace it.
- Someone with full database owner rights could rebuild the whole register. In real use, copy its latest hash somewhere else every day.
- A device key protects against stolen passwords and cookies, not against malware running on that same office computer.
- Daily backups, a second sign-in factor and an outside security test are needed before real use. The demo has none of them.
- Reviewer mode lets anyone with the code register a browser and add their network. It exists for the demo. Set `REVIEWER_MODE=false` in real use.
- Whoever holds the server's environment variables can decrypt contacts.

More detail: [docs/security-note.md](docs/security-note.md).

## Real and simulated

| Part | Status |
|---|---|
| Enquiry form, web chat, walk-in desk | Real |
| WhatsApp, SMS, email, calls, video | **Simulated.** The `/phone` page plays the student. Messages go through the same signed gateway a real provider would call; WhatsApp payloads follow Meta's webhook format. No real messages are sent and no number is ever dialled. Calls and video have no audio |
| AI assist | Real when `GROQ_API_KEY` is set, otherwise rule-based |
| Students, staff, messages | Synthetic sample data. Sample numbers start with 00000 and can't be dialled |

## AI tools used

| Tool | Used for |
|---|---|
| Claude | Planning, screen design, documents and slides |
| Claude Code | Writing and testing the code |
| Groq, model `openai/gpt-oss-120b` | Inside the app: conversation summary, next step and draft reply, only when a counsellor clicks. Names and contacts are removed first, and a person always checks and sends |

## Open source used

| Package | Licence | Used for |
|---|---|---|
| [Next.js](https://github.com/vercel/next.js) | MIT | Web framework |
| [React](https://github.com/facebook/react), React DOM | MIT | User interface |
| [postgres](https://github.com/porsager/postgres) (Postgres.js) | Unlicense | Database driver |
| [Zod](https://github.com/colinhacks/zod) | MIT | Input validation |
| [Lucide](https://github.com/lucide-icons/lucide) (lucide-react) | ISC | Icons |
| [server-only](https://www.npmjs.com/package/server-only) | MIT | Keeps server code out of the browser |
| [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss), @tailwindcss/postcss | MIT | Styles |
| [TypeScript](https://github.com/microsoft/TypeScript) | Apache-2.0 | Language |
| [Vitest](https://github.com/vitest-dev/vitest) | MIT | Tests |
| [tsx](https://github.com/privatenumber/tsx) | MIT | Runs the migrate and seed scripts |
| [Playwright](https://github.com/microsoft/playwright) (playwright-core) | Apache-2.0 | Browser checks during development |
| [IBM Plex Sans](https://github.com/IBM/plex), IBM Plex Sans Devanagari | SIL Open Font License 1.1 | Fonts, loaded through `next/font` |
| [PostgreSQL](https://www.postgresql.org/) 16 (Docker image `postgres:16-alpine`) | PostgreSQL License | Database |
| @types/node, @types/react, @types/react-dom | MIT | Type definitions |

No code or templates from other projects were copied.
