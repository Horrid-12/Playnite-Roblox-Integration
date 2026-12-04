# Security Policy

## Supported Versions

Only the latest release is supported with security fixes.

## Reporting a Vulnerability

Do not open a public issue for a security vulnerability.

Report vulnerabilities privately through [GitHub's private vulnerability reporting](https://github.com/Horrid-12/Playnite-Roblox-Integration/security/advisories/new). Include:

- A description of the vulnerability and its impact.
- Reproduction steps or a proof of concept.
- The affected version or commit.
- Any suggested mitigation.

Do not include a `.ROBLOSECURITY` cookie or other real credentials in a report. Redact sensitive values.

## Credential Handling

Cookie-authenticated accounts store the `.ROBLOSECURITY` cookie in plaintext in Playnite's extension settings. Anyone who can read that file can use the cookie until it expires or is revoked. Prefer public mode when possible, protect the Playnite profile, and revoke a cookie immediately if it may have been exposed.

The extension sends credentials only to Roblox endpoints required for authentication and library features. It does not send credentials to this project or other third parties.
