# GitHub Actions pinning policy

Every third-party `uses:` entry must reference a full 40-character commit SHA.
Keep the upstream release or major line in a trailing comment so Dependabot can
propose updates without making the executed revision mutable.

Before accepting an update, confirm the commit belongs to the named upstream
repository and review its release notes. (In the source repository
`airmang/python-hwpx-automation`, `plugins-src/scripts/check_public_hygiene.py`
also enforces SHA pinning across templates and workflows.)
Local actions referenced with `./` are exempt.
