<p><img src="public/logo.svg" alt="EduCRM" height="40"></p>

**Student numbers stay sealed, even from the people who call them.**

EduCRM is an admissions CRM for colleges. Counsellors answer students on every channel from one desk, but never see a phone number or email. Student data opens only on registered browsers on the office network.

**Live demo:** https://educrm-arnav-bansal.vercel.app/

## Try it in 6 steps

The test password and reviewer code are in the submission form.

1. Sign in as `priya@example.com` and register your browser with the reviewer code.
2. Open `/phone` in another window. As Aarav, send `Papa se baat kariye, 00000 48874`.
3. See it arrive on the desk with the number sealed.
4. Press **Draft reply**, check the draft and send it.
5. Press **Leave office**. Student data closes. Press **Return to office**.
6. Open **Break-in test** and press **Run all 8**. Every attack should be refused.

| Test account | Role |
|---|---|
| `priya@example.com` | Counsellor |
| `arjun@example.com` | Team lead |
| `sunil@example.com` | Manager |

All accounts share one test password. The first page can take a few seconds while the free database wakes up.

## What makes it different

- **Sealed numbers.** Numbers typed inside messages are sealed too, even in Hindi digits. No role has a reveal button.
- **AI that never learns who the student is.** Names and contacts are removed before Groq sees the text. It drafts in Hindi, Hinglish or English, and a person always sends.
- **Six checks on every staff request.** A stolen password doesn't open student data outside the office.
- **Break-in test.** Run eight attacks on the app from inside the app.
- **Access receipt.** Students see who opened their details, why and how often, and can stop all contact.

## Run it on your computer

You need Node.js 22, Git and Docker.

```bash
git clone https://github.com/ArnavBansal09/EDUCRM.git
cd EDUCRM
npm install
cp .env.example .env.local   # fill it in, see SETUP.md
npm run db:local
npm run migrate
npm run seed
npm run dev
```

Then open http://localhost:3000. Windows steps, every setting and deployment are in [SETUP.md](SETUP.md).

## Real, simulated and AI

- **Real:** enquiry form, web chat and walk-in desk.
- **Simulated:** WhatsApp, SMS, email, calls and video, through the same signed gateway a real provider would use. No real message is sent.
- **AI in the app:** Groq, `openai/gpt-oss-120b`, for the summary, next step and draft reply.
- **AI used to build it:** Claude for planning, screen design, documents and slides. Claude Code for writing and testing the code.
- All student data is synthetic.

## More

- [Architecture diagram, security model and open source used](docs/ARCHITECTURE.md)
- [Security note](docs/security-note.md)
- [Cost per user](docs/cost-per-user.xlsx)
- [Tech stack](docs/tech-stack.md)
