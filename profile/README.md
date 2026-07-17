# Naust

A self-hosted email platform designed for ownership and simplicity. Deploy on bare metal or Docker with a single command: mail delivery, spam filtering, DNS, TLS, calendars, contacts, and webmail managed from one admin panel.

## Projects

- **[naust](https://github.com/naust-mail/naust)** - the core mail server, including provisioning, the Go control-plane daemon, and administration UI.
- **[naust-docs](https://github.com/naust-mail/naust-docs)** - documentation and the website at [naust.email](https://naust.email).
- **[naust-jmap](https://github.com/naust-mail/naust-jmap)** - a Go-native JMAP server runtime and framework.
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
