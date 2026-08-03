# Teedy documentation

Self-hoster documentation for this fork of Teedy. Start with
[getting started](getting-started), then dip into the reference pages as needed.

## Contents

| Page | What it covers |
|------|----------------|
| [Getting started](getting-started) | Docker Compose quick start (H2 for testing, PostgreSQL for production), first login, and changing the admin password |
| [Configuration](configuration) | The complete environment-variable and JVM `-D` property reference, plus the data directory and backup |
| [Authentication](authentication) | Local login, OIDC/SSO (Authelia & generic), reverse-proxy/oauth2-proxy header auth, LDAP, 2FA, the provisioning contract, and a login-failure troubleshooting table |
| [Documents](documents) | Files and versions, relations, viewer rotation, bulk operations, PDF / full-account export, custom metadata, the activity trail, and the trash |
| [Tags & filtering](tags-and-filtering) | Tags and nesting, clickable tag chips, auto-tagging rules, saved filters, and the full search-query syntax |
| [Inbox scanning](inbox) | Import email into Teedy over IMAP: connection setup, how mail becomes a document, auto-tagging, and delete-after-import |
| [Cookbook](cookbook) | End-to-end recipes wiring the features together — invoice intake, self-hosted setup, paper archive, team review, scripted ingestion, and lifecycle management |
| [Vocabulary](vocabulary) | Admin-managed controlled value lists that back dropdown metadata fields |
| [Workflows](workflows) | Multi-step approval routes: concepts, lifecycle, webhooks, and two worked sample workflows |
| [Sharing & permissions](sharing-and-permissions) | ACLs, hierarchical groups, guest access, public share links, and comments |
| [Admin guide](admin-guide) | Users and quotas, webhooks, tag rules, audit log, branding, and SMTP/OCR settings |
| [REST API](api) | Authentication methods (session vs API key), request format, key resources, and curl examples |
| [FAQ & troubleshooting](faq-troubleshooting) | Common failures and their fixes, with pointers to the deeper pages |

## Related documents at the repository root

- [RECOVERY.md](https://github.com/fmaass/teedy-docs/blob/main/RECOVERY.md) — account and admin recovery paths (with and without SMTP)
- [SECURITY.md](https://github.com/fmaass/teedy-docs/blob/main/SECURITY.md) — how to report a security vulnerability
- [CHANGELOG.md](https://github.com/fmaass/teedy-docs/blob/main/CHANGELOG.md) — release history
- [README.md](https://github.com/fmaass/teedy-docs/blob/main/README.md) — project overview and fork highlights
- [docs-importer](https://github.com/fmaass/teedy-docs/blob/main/docs-importer/README.md) — a standalone Node.js tool for a
  one-off or watched bulk import of files from a local folder (separate from the
  built-in [IMAP inbox scanning](inbox))
