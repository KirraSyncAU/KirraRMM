# KirraRMM

A KirraSyncAU product.


<!-- kirra-e8-security -->
## 🛡 Security first — Essential Eight aligned

![Security first](https://img.shields.io/badge/Security-first-6d28d9) ![Essential Eight aligned](https://img.shields.io/badge/Essential%20Eight-aligned-0f766e) ![Password recovery](https://img.shields.io/badge/Password-recovery%20added-16a34a) ![No backdoor](https://img.shields.io/badge/No-backdoor%20%2F%20no%20default%20password-b91c1c)

**KirraRMM is built security-first, following the Australian Cyber Security Centre (ACSC) Essential Eight.** Security is not an add-on: it is part of the KirraSyncAU Build SOP applied to every project — secure sign-in, least-privilege access, patching, backups, audit logging, and plain-English guidance for normal users. *(Essential Eight aligned/followed — this is a design and build standard, not a formal ACSC certification.)*

- **Secure sign-in by default** — password show/hide (👁) on every password field, live password-strength meter, confirm-password on setup/reset, and an Essential Eight recommendation card on the login and setup screens.
- **Password recovery added** — one-use recovery codes shown once at setup in an in-app modal (copy / download / print, with a “saved securely” tick before you continue), TOTP two-factor authentication with backup codes, KirraNAS SSO admin reset where connected, and local console/SSH or timed one-use USB/share reset-file recovery for the owner. **No backdoor and no default/master password.**
- **Account protection** — failed-login lockout, sessions cleared on reset, and every recovery attempt audit-logged in the Log Viewer / Agent Actions journal.
- **Essential Eight in practice** — application control and patching guidance, restricted admin privileges, multi-factor authentication, regular backups with restore testing, and hardening defaults are built into setup, Pre-Install/Post-Install and Help guidance across KirraSyncAU apps.

![KirraRMM secure sign-in — password eye, strength meter, Essential Eight card and password recovery](docs/screenshots/login-essential-eight.svg)

📖 Full guide: [docs/ACCOUNT-RECOVERY.md](docs/ACCOUNT-RECOVERY.md) — recovery codes, 2FA, SSO/console reset, and what to do if you are locked out.
<!-- /kirra-e8-security -->

## ⭐ Agent Actions (planned)

Coming to KirraRMM, following KirraWatch: a visible **Agent Actions** log in the portal menu reporting every agent task in plain English with expandable technical detail. Agents will auto-create tickets/cases and auto-close them only when verified; anything waiting on you will sit in **Action Needed**, with a weekly report summary. *Planned, not yet built.*

## ⬇ Agent download

**Planning stage: no KirraRMM agent, portal or UI exists yet —
there is nothing to download, and no placeholder binary is
offered.**

When the KirraRMM agent ships, it will follow the Kirra agent
download standard (see KirraNAS `docs/agent-download-standard.md`):
an **Integrations → Agent download** section beside the token
panel listing the Windows EXE / MSI / BuildKit (and Linux/macOS
agents if shipped) with version, SHA-256 computed from the real
built file, and install steps; no binary committed to GitHub,
downloadable from the portal only when the real file is placed in
`agent-downloads/`, otherwise BuildKit/source + GitHub releases
links. Each agent gets its own token; installing another agent
reuses the existing token unless the app mints per-device tokens.

## Help → About

KirraRMM is planning-stage: there is no agent, portal or UI yet. When the UI ships it will follow the Kirra standard: **❓ Help →
⭐ About** inside Help (no separate About tab), small version in the
header/footer clicking through to About, and Copy system info
(version + browser only, no passwords or tokens). Until then this section
is the About page:

- **Version/build:** no release yet (planning) — see
  [releases/updates](https://github.com/KirraSyncAU/KirraRMM/releases) and
  [changelog](https://github.com/KirraSyncAU/KirraRMM/blob/main/CHANGELOG.md)
- **Repository:** [github.com/KirraSyncAU/KirraRMM](https://github.com/KirraSyncAU/KirraRMM) ·
  **Organisation:** [github.com/KirraSyncAU](https://github.com/KirraSyncAU)
- **Report an issue:** [github.com/KirraSyncAU/KirraRMM/issues](https://github.com/KirraSyncAU/KirraRMM/issues)
  — include your OS/browser and what you expected; never include passwords or tokens
- **Credit:** concept, idea and project management — **Rasel Mahmud**
  (founder); developers **Ashi and Arizrah** on his team
- **Licence:** MIT · **Copyright contact:** KirraSyncAU@gmail.com

## Copyright

Copyright and takedown notices: see [COPYRIGHT.md](COPYRIGHT.md) — contact **KirraSyncAU@gmail.com**.
