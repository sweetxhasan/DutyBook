# DutyBook — Firebase + Vercel

## ⚠ "Account create failed / PERMISSION_DENIED" — FIX FIRST (1 minute)

Account creation reads/writes Firebase Realtime Database directly (the app
uses its own phone + password accounts, not Firebase Auth). If the database
rules are still locked — the default, or an expired 30-day "test mode" —
Firebase rejects **every** read and write with `PERMISSION_DENIED`, so no
account can be created and nobody can log in. Code alone cannot open the
database; the rules must be published once, by the project owner:

1. Open **console.firebase.google.com** → project **perfectoryvoices**
2. Left menu: **Build → Realtime Database** (NOT Firestore)
3. Top tab: **Rules**
4. Delete everything there and paste the full contents of
   `database.rules.json` from this zip
5. Click **Publish** → wait ~1 minute → reload the deployed site

If Realtime Database does not exist yet: **Create Database** → Start (any
mode) → then do steps 3–5 above. Publishing these rules is the permanent
fix; test mode alone locks again after 30 days.

The app now helps you spot this: if permission is denied, the login/signup
screen shows this same fix with a **Copy Rules** button, and account
creation writes user + phone index + settings + session in **one atomic
update**, so a failed signup can no longer leave a half-created account
behind that blocks a retry with "number already exists".

---


Full DutyBook web app connected directly to Firebase Realtime Database.
The Firebase config is hardcoded in `app.js` (top of the file) — no env vars,
no build step. Deploy the contents of this folder to Vercel as-is.

## Features

- Accounts: register / login with mobile number + password (multi-step signup
  with Bangla voice guide on the login/signup screens)
- Daily attendance: present / absent / holiday / makeup, morning check on Home
- Duty 8 AM–5 PM normal; overtime 5–7 PM is paid **with** the salary; duty
  after 7 PM (9 / 10 / 11 PM) is **separate extra pay**, never added to the
  salary total — both use the **same** per-hour overtime rate, decimals
  allowed (e.g. 38.39)
- Evening prompts with expiry: 5 PM asks about duty till 7 PM (expires at
  7 PM), then 7 PM → 9 PM, 9 PM → 11 PM, 11 PM confirmation. An unanswered
  prompt is never shown after its window; only an explicit "No" stops the chain
- History: every date of the month with total duty hours and pay, any past
  day fully editable (Edit → Duty screen)
- Thursday prompt: is Friday a holiday? Friday duty/overtime can be added
- Live chat: group + direct messages (realtime via Firebase), optimistic
  sending, unread badge on the Chat nav item (max 9, then 9+), audio/video
  call signalling with incoming-call popup, mute/camera controls
- Profile photo: full editor before upload — drag crop, zoom, rotate,
  flip, brightness/contrast, output 256 / 512 / 1024 px
- Notifications + Settings (message / call / reminder / voice-guide toggles,
  browser notification permission)
- Admin panel: the account with phone **01839125072** is admin — edit or
  delete any user, per-user message/call permissions, global chat on/off
  and calls on/off, any user's monthly records editable, gold "Super
  Message" announcements in the group chat
- UI: Qwen AI-style liquid glass — Fugaz One titles, Outfit body,
  Hind Siliguri Bangla, floating glass header, floating 50px-radius bottom
  dock (active tab shows icon only)
- Icons: the same stroke SVG icon set as the main DutyBook app everywhere —
  auth tabs and field labels/inputs (phone, lock, user, wallet, clock, star),
  voice guide, attendance/status buttons, salary summary cards, Duty,
  History, Chat (call, video, send, super-message star), Profile, Settings,
  Notifications, Admin and the photo editor — no emoji icons

## Deploy on Vercel

Option A — Vercel CLI:

```
npm i -g vercel
vercel --prod
```

Option B — Git: push this folder to a GitHub repo and import it in Vercel.
Framework preset: **Other**. No build command, no output-directory change,
no environment variables.

Option C — Drag & drop this folder at vercel.com/new.

## Firebase setup (one time)

1. In the Firebase console for project `perfectoryvoices`, open
   **Realtime Database → Rules** and paste the contents of
   `database.rules.json`, then Publish. DutyBook uses its own phone +
   password accounts (not Firebase Auth), so the database must be readable
   and writable by the app; anyone with the database URL can read/write it —
   only share the deployed link with your own workers.
2. Nothing else to configure: the app creates its data nodes
   (`users`, `phoneIndex`, `sessions`, `attendance`, `messages`, `calls`,
   `notifications`, `appConfig`, …) on first use.

## Files

- `index.html` — page shell
- `app.js` — the whole app, with the Firebase config hardcoded at the top
- `style.css` — liquid-glass theme
- `assets/` — Bangla voice-guide clips for login/signup
- `vercel.json` — SPA rewrite + long cache for the voice clips
- `database.rules.json` — Realtime Database rules to paste in Firebase
