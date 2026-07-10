# Security Policy

## Reporting a vulnerability

Report security vulnerabilities privately via GitHub Security Advisories on
the repository the issue affects:

- [naust-mail/naust](https://github.com/naust-mail/naust/security/advisories/new) - the mail server, setup scripts, control-plane daemon, admin UI
- [naust-mail/rav](https://github.com/naust-mail/rav/security/advisories/new) - the webmail client
- [naust-mail/naust-docs](https://github.com/naust-mail/naust-docs/security/advisories/new) - naust.email (docs site, low severity by nature - no user data flows through it)

If you are unsure which repo an issue belongs to, report it against
`naust-mail/naust` and it will be redirected.

**Do not open a public issue for a security vulnerability.**

## Threat model and hardening details

`naust-mail/naust` has a full [security guide](https://github.com/naust-mail/naust/blob/main/.github/SECURITY.md)
covering the threat model, TLS configuration, brute-force protection, DNSSEC/DANE,
and spam filtering for a running instance. This org-level policy only covers
how to *report* an issue - see that document for what a configured box actually protects against.
