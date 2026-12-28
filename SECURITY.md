# Security Policy

Version 1.0, December 2026


## Privacy & Local-First Architecture

GraphLens™ is designed as a local-first static analysis tool:

- All analysis, parsing, processing, graph construction, and caching run locally inside your IDE environment.
- Your source code and project data are never uploaded to external servers.
- GraphLens does not require executing or compiling your application (`ng serve` is not needed).


## Official Distribution & Verification

The official website [https://graphlens.dev](https://graphlens.dev/) serves as the primary reference for documentation and links to the official distribution channels listed below; binaries are not distributed directly through the website.

GraphLens is proprietary software distributed **exclusively** as a packaged extension (`.vsix`) via official marketplaces and release pages:

- VS Code Marketplace: https://marketplace.visualstudio.com/items?itemName=GraphLens.graphlens (verified publisher: `GraphLens`)
- Open VSX Registry: https://open-vsx.org/extension/GraphLens/graphlens (verified namespace: `GraphLens`)
- GitHub Releases: https://github.com/GraphLens/graphlens/releases (official `GraphLens` organization)

Before installing from a marketplace, verify that the extension ID is `GraphLens.graphlens` and carries the official verification badge on the marketplace.

Every official release package (`.vsix`) is scanned with **VirusTotal**. A direct link to the scan report is provided on each GitHub Release page as well as in the `VirusTotal` badge at the top of the repository `README.md`.


## Supported Versions

Only the latest minor release line (currently `0.4.x`) of GraphLens receives active bug fixes and security updates. Earlier versions are unsupported and should be upgraded to the latest release.

Issues in unsupported versions (`< 0.4.0`), third-party host editors, or unofficial redistributions are outside the scope of this policy.


## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

If you discover a potential security issue, please report it privately using one of the following channels:

1. **GitHub Private Vulnerability Reporting** (preferred): submit a report via the **Security** tab of this repository.
2. **Email**: send details to [support@graphlens.dev](mailto:support@graphlens.dev) with the subject line `[SECURITY] Brief description`.

### What to Include

To help reproduce and resolve the issue quickly, please include as much of the following as possible:

- GraphLens version: [e.g., `0.4.3`]
- Editor and version: [VS Code, VSCodium, Cursor, etc.]
- OS and version: [Windows 11, macOS, Linux, etc.]
- Angular version: [e.g., `22.x.x`]
- Project structure: [e.g., NgModule or Standalone API, lazy loading]
- Is `strict` mode enabled in tsconfig?: [Yes/No]
- Clear steps to reproduce the issue or a minimal Angular project snippet
- Potential impact and any suggested mitigation, if known

### Response Process

- **Acknowledgment:** You will typically receive an acknowledgment within **3–5 business days**.
- **Assessment & Updates:** Once confirmed, we will investigate the impact and keep you informed of remediation progress.
- **Coordinated Disclosure:** We ask that you allow reasonable time for a fix to be released before any public disclosure.
