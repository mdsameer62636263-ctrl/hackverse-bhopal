# CareBridge — Health for Everyone

CareBridge is a mobile-first healthcare information app for emergency contacts, cautious first-aid and health guidance, optional nearby-care searches, and essential offline access. It is an educational resource, not a medical provider or emergency dispatch service.

## Project structure

- `frontend/` — HTML, CSS, browser JavaScript, icons and service worker.
- `backend/` — Express server, SQLite configuration and server-side data.
- `test/` — backend integration tests.
- `package.json` — root commands that start or test both parts.

The backend serves the `frontend/` directory from the same origin, so no separate frontend server is required.

## Requirements

- Node.js 20 or newer and npm
- A modern browser; location and service-worker features need `localhost` or HTTPS

## Run locally

PowerShell mein project folder se ye commands chalayein. Agar aapka project kisi aur folder mein hai, pehle us folder mein `cd` karein:

```powershell
cd C:\Users\mdsam\OneDrive\Desktop\MLH
npm install
if (-not (Test-Path .\backend\.env)) { Copy-Item .\backend\.env.example .\backend\.env }
notepad .\backend\.env
```

Notepad mein `GEMINI_API_KEY` ke saamne apni key apne computer par paste karein. Key ko chat, frontend files, ya screenshots mein share na karein. `GEMINI_MODEL` ko `gemini-3.8-flash` rehne dein, phir file save karke Notepad band karein. Agar `backend\.env` pehle se hai, command use overwrite nahi karega.

Server start karne ke liye:

```powershell
npm start
```

Browser mein [http://localhost:3000](http://localhost:3000) kholein. Development ke dauraan automatic restart ke liye `npm run dev` use kar sakte hain. Frontend aur API isi Express server se chalte hain; alag frontend server ki zaroorat nahi.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `NODE_ENV` | `development` | Use `production` behind HTTPS for secure cookies and production security headers. |
| `PORT` | `3000` | HTTP port. |
| `DATABASE_PATH` | `backend/data/carebridge.sqlite` | SQLite database file, relative to the project root unless absolute. |
| `GEMINI_API_KEY` | *(empty)* | Google Gemini key. Isse sirf `backend/.env` ya server environment mein rakhein—frontend mein kabhi nahi. Key na ho to CareBot reviewed FAQ demo use karta hai. |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Gemini model name; apne Google AI Studio account mein available model use karein. |

Project mein `@google/genai` SDK dependency ke roop mein listed hai, isliye `npm install` SDK bhi install karta hai. Server `backend/.env` ko automatically load karta hai. Key add ya update karne ke baad `npm start` server ko stop karne ke liye `Ctrl+C` dabayein, phir dobara chalayein. `.env` files aur SQLite data version control se ignored hain. Production mein HTTPS, updated dependencies, protected persistent storage aur backups configure karein. Rate limiter abhi single server process ki memory use karta hai.

### CareBot safety and privacy

- CareBot is educational and non-diagnostic. It does not prescribe medicine, use tools, contact emergency services, or look up private files.
- The reviewed FAQ is available offline. AI responses are only available online and only when a server-side provider key is configured; without one, the UI labels replies as **Demo FAQ**. Provider failure falls back to a known FAQ when available and otherwise states that AI is unavailable.
- Messages are held in browser memory and sent to the backend only when asking for an AI reply. The app does not save conversations or log message content. Clear chat erases the in-memory conversation. A configured AI provider receives the message and bounded recent context to generate the response; do not share identifying or private medical information.
- Emergency symptoms are answered locally before an AI request, with instruction to call 112 in India or local emergency services. CareBot cannot place the call; the existing SOS feature remains available.
- The chatbot API validates input, bounds conversation context, checks same-origin browser requests, and applies per-IP rate limiting. AI output is rendered as text; only known HTTPS source links from the reviewed list are clickable.
- Provider responses that look like diagnosis or individual medicine/dose instructions are replaced with a conservative safety response.

## Features

- Responsive home dashboard, navigation, dark mode and English, Hindi and Hinglish language choices.
- Emergency contacts for India (112, 108, 102 and 1091), plus a persistent SOS control. Every call link is behind a review step; CareBridge never places calls itself.
- Educational first-aid and health-awareness information with clear limits and advice to seek professional help.
- Optional one-time browser location sharing or manual place search. Search sends the entered place or approximate coordinates to public OpenStreetMap Nominatim/Overpass services. CareBridge does not store or continuously track location. Public listings may be incomplete.
- A service worker caches the application shell and static guidance. Emergency contacts and educational sections remain available offline; login and live nearby searches require connectivity.
- CareBot is available to guests in English, Hindi, and Hinglish, with privacy-preserving in-memory chat, a reviewed offline FAQ, emergency guidance, and server-side Google Gemini integration through `@google/genai`.
- Guest access without an account.
- SQLite-backed account signup/sign-in, bcrypt password hashes, password confirmation, strength feedback, sign-out, session expiration, account deletion, and one-time password reset tokens in development.
- Accessible landmarks, skip link, visible keyboard focus, native dialogs, status announcements, reduced-motion support and keyboard-operable controls.

## Authentication and security notes

- Passwords are never stored in plaintext. Passwords are hashed with bcrypt (12 rounds); the server enforces the password policy and rejects a small list of common weak passwords.
- Sessions use random identifiers in Secure (in production), HttpOnly, SameSite cookies. Only a SHA-256 digest of each session identifier is stored in SQLite. Authentication tokens are not placed in local storage.
- Mutating API requests require a same-site CSRF token. Helmet supplies a restrictive content-security policy, API JSON is size-limited, and authentication/reset endpoints are rate-limited.
- Development password resets return a short-lived reset token in the response and log it to the development server console for local testing. This is intentionally disabled in production. No email delivery provider is configured, so password resets in production return a clear unavailable error until a verified email-delivery integration is added.
- Configure `NODE_ENV=production` only behind HTTPS; the session cookie is Secure in that mode. The in-memory rate limiter is suitable for a single process, not a horizontally scaled deployment.
- Account deletion removes the account and its sessions from this application. It cannot remove browser cache already stored on the user's own device.

## Tests

Run the backend authentication integration test:

```powershell
npm test
```

The integration test starts an isolated server and temporary SQLite database, then checks password-policy validation, CSRF enforcement, signup, session cookies, sign-out, password reset, account deletion, and CareBot demo/safety/language/input protections.

For manual browser checks, verify:

1. Use the language selector, theme control and navigation at desktop and narrow mobile widths.
2. Open SOS from the page and from the sign-in dialog; select a number, review it, then confirm to open the phone app.
3. Use Continue as guest and confirm the emergency and health content remains available.
4. Create an account with a valid password, refresh to confirm the session persists, sign out, then sign in again.
5. In development, request a password reset, use the displayed development token, and confirm the previous password no longer works.
6. Delete the account from Account settings and confirm it is signed out.
7. Search by a place name or grant location once; check the disclosed OpenStreetMap request. Disable the network and reload after the service worker has installed to check cached guidance and emergency contacts.
8. Use only a keyboard to navigate, open/close dialogs, and reach all controls. Browser accessibility tools can supplement these checks.
9. Open CareBot as a guest, try the fever, first-aid, dehydration and emergency prompts in English, Hindi and Hinglish, use a follow-up, submit feedback, clear chat, then minimize/maximize/close the panel.
10. With the network disabled, ask a supported FAQ and confirm it is labeled Offline FAQ; ask an unsupported question and verify the chatbot says AI is unavailable offline. Confirm SOS remains operable while CareBot is open.

## Limitations

- This is a lightweight product foundation, not a certified clinical resource. Information is general, non-diagnostic and should be reviewed by qualified local health professionals before real-world deployment.
- Emergency number availability and nearby healthcare listings vary. Search results come from public map data, are internet-dependent and are not endorsements.
- Production email delivery/password recovery, account verification, shared rate-limit storage, database backup/retention policy, and operational monitoring need to be configured before production use.
- HTTPS is required in production. The development server itself is plain HTTP and intended only for local use.
