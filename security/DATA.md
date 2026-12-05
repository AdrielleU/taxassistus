# Data classification and flow (rules 4.1–4.7)

Reviewed: 2026-12-05

This is a public repository: it holds code, templates and the public state rate table only.

| Data | Class | Comes from | Stored in | Who can access (15.3) | Retention (21.4) |
|---|---|---|---|---|---|
| Tax documents (W-2, 1099, 1098, receipts, returns) | PII / confidential (SSNs, account numbers, income) | the user | `my_tax_files/` on the user's computer or the Docker host (git-ignored) | the user; Docker mode: everyone with the login | the user's choice |
| Ledgers, `profile.yml`, `status.js` | PII / confidential | the user, `tools/taxassist.py` | `my_tax_files/` | as above | the user's choice |
| Login user and bcrypt hash | confidential (secret) | `.env` | host `.env`, Caddy container env | host admin | until changed |
| `state_tax_rates.csv`, `templates/`, code | public | repo | git, image | public | in git |

## Encryption per data store (rules 14.1–14.12)
| Store | At rest | In transit | In backup | Keys held by |
|---|---|---|---|---|
| `my_tax_files/` on the user's computer / Docker host | host disk encryption: user's choice (unconfirmed) | — | not provided by the tool (unconfirmed) | the user |
| Browser ↔ local server | — | plain HTTP on loopback only (stays on the machine) | — | — |
| Browser ↔ Docker server | — | plain HTTP on `:80` / port 17202; TLS must be added in front (unconfirmed) | — | — |
| Container registry image (code only) | registry-managed | TLS | registry | GitHub |

## Third-party services that receive data (rules 20.2, 20.3)
| Service | Data it receives | Agreement (SOC 2 report / BAA / DPA) |
|---|---|---|
| None by default | the tool sends nothing on its own | — |
| AI app the user chooses (Claude, ChatGPT, Gemini, Grok) | the files the user uploads or lets it read | the user's own agreement with that vendor (unconfirmed) |
| GitHub (repo, Actions, container registry) | code only | GitHub terms |

Classes: public · internal · confidential · PHI/PII.

## Rules for this project
- Test and example data is synthetic; real tax files stay in `my_tax_files/` and are blocked by `.githooks/pre-commit`.
- Files of these types never enter git or images: csv (except templates and the rate table), xls*, pdf, images, zip (`.gitignore`, `.dockerignore`).
