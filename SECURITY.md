# Security Policy

## Reporting a Vulnerability

Please report security issues privately instead of opening a public issue. Use GitHub Security Advisories on the affected repository when available, or contact the maintainer at `andy@starship.nexus`.

Include the affected repository/package, OPNsense version, reproduction details, and any relevant logs with secrets redacted.

## Scope

These plugins run on an OPNsense firewall and may handle privileged networking, service credentials, or account data. Do not publish exploit details or sensitive configuration before a fix is available.

## Security Notes

- Keep plugin management interfaces on trusted LAN/VPN networks unless protected by TLS and firewall rules.
- Never commit API tokens, signing keys, certificates, `/conf/config.xml` backups, `device.json`/ADI data, logs, or built `.pkg` artifacts.
- Services run as unprivileged plugin users where applicable; report any path/permission issue that allows privilege escalation.
