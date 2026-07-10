# Naust

A self-hosted email server you fully own and operate. Bare metal or Docker.
One command installs everything: sending, receiving, spam filtering, DNS,
TLS, calendars, contacts, and webmail, all under one admin panel.

Naust began as a hard fork of [Mail-in-a-Box](https://mailinabox.email) and
has since diverged significantly: a Go control plane, a Vue 3 admin UI,
rspamd, Radicale, Docker support, and a rebuilt webmail client.

## Projects

- **[naust](https://github.com/naust-mail/naust)** - the mail server itself: setup scripts, the Go control-plane daemon, and the admin UI.
- **[naust-docs](https://github.com/naust-mail/naust-docs)** - [naust.email](https://naust.email), including the documentation.
- **[rav](https://github.com/naust-mail/rav)** - the bundled webmail client.

## Getting started

```bash
git clone https://github.com/naust-mail/naust.git
cd naust
sudo setup/install.sh
```

See the [getting started guide](https://naust.email/docs/getting-started) for
prerequisites, Docker instructions, and configuration options.

## Contributing

Each repo has its own `CONTRIBUTING.md` with project-specific setup
instructions. General conduct and security reporting policy for the org are
in this repo's [`CODE_OF_CONDUCT.md`](https://github.com/naust-mail/.github/blob/main/CODE_OF_CONDUCT.md)
and [`SECURITY.md`](https://github.com/naust-mail/.github/blob/main/SECURITY.md).
