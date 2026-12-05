# Security policy

## Supported versions

Security fixes are applied to the latest marketplace release. Because the plugin
pins its MCP runtime, users should upgrade the whole plugin rather than replacing
one stack component in place.

## Reporting a vulnerability

Do not disclose vulnerabilities in a public issue, discussion, or pull request.
Use GitHub's private vulnerability reporting form:

<https://github.com/airmang/hwpx-plugins/security/advisories/new>

Include the plugin version, host, launcher mode, workspace layout, a minimal
reproducer, and impact. We aim to acknowledge a report within 3 business days
and provide a status update within 10 business days.

If the private form is unavailable, open a public issue containing no sensitive
details and ask the maintainer for a private reporting channel.

## Supply-chain controls

GitHub Actions in this distribution catalogue repository are pinned to full commit
SHAs, Dependabot monitors GitHub Actions updates, pull requests receive dependency
review, and CI checks that private vulnerability reporting stays enabled.

Source-level supply-chain controls — including Dependabot updates for `uv.lock`,
Claude runtime refresh PRs, CodeQL scanning of Python launchers and scripts,
CycloneDX JSON SBOM generation, and bundle-to-template validation — run in the
source repository [`airmang/python-hwpx-automation`](https://github.com/airmang/python-hwpx-automation)
under `plugins-src/`.
