# Threat model (rule 1.6) — keep it to one page; review when the architecture changes

Reviewed: 2026-12-05

This is a public repository: these files describe the software, never a user's taxes.

## What we protect
- The user's tax documents and ledgers in `my_tax_files/` (W-2s, 1099s, receipts, IDs and account numbers)
- The login in front of the optional Docker server, and the integrity of the published image (`ghcr.io`)

## Entry points
- `TaxAssistUS.html` opened from disk (makes no network calls)
- `tools/taxassist.py serve`: local web server on `127.0.0.1:8765`, rejects cross-site requests and foreign `Host` headers
- Optional Docker server (`docker-compose.yml`): Caddy basic auth (`docker/Caddyfile`) on host port 17202 → `taxassist`
- AI apps the user points at the folder (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `GROK.md`)
- Workflows: `.github/workflows/image.yml` (builds and pushes the image), `.github/workflows/state-rates-check.yml`

## Trust boundaries
- user's computer (files stay local) → online AI service only when the user uploads files
- Docker mode: network → Caddy login (plain HTTP) → `taxassist` (read-only, non-root) → `my_tax_files/` bind mount
- other containers on the shared `network_container` can reach `taxassist` without the login

## Top threats and what stops them
| Threat | Mitigation | Rule |
|---|---|---|
| Tax files committed to the public repo | `my_tax_files/*` git-ignored; `.githooks/pre-commit` blocks tax files and SSN/EIN-shaped text | 2.7, 4.2 |
| A website in the browser reads the local server | binds `127.0.0.1`, refuses cross-site requests and foreign `Host` headers (DNS rebinding) | 11.9 |
| Someone on the network opens the Docker server | bcrypt basic auth; compose refuses to start without it | 15.8 |
| Password and tax files sent in clear over the network | tracked privately (R-TAX-01, acknowledged 2026-12-05) | 14.1, 11.9 (open) |
| Another container on the shared network reads tax files | tracked privately (R-TAX-02, acknowledged 2026-12-05) | 14.3 (open) |
| Tax data sent to an AI vendor | user's choice; README tells users to redact SSNs and account numbers first | 20.2 (user-side) |
| Vulnerable image | non-root, read-only, all capabilities dropped; base image pinned by tag, not digest; no image scan seen | 5.6, 7.2 (open) |

## Open risks
Tracked privately in the company risk register while unfixed; security acknowledged them on 2026-12-05: R-TAX-01, R-TAX-02, R-TAX-03, R-TAX-04, R-TAX-05.
Details are not published until fixed (then they move to the changelog).
