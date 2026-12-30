# KirraRMM — agent download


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

Concept, idea and project management — Rasel Mahmud (founder). Developers: Ashi and Arizrah. MIT. Copyright contact: KirraSyncAU@gmail.com
