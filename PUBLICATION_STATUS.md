# Publication status — 16 December 2026

## Published

- Independent repository: https://github.com/PiraticaX/Q-Studio-Website
- GitHub Pages workflow deployed main successfully.
- Custom domain configured: q-studio.qiris.in.
- GoDaddy: removed the four old q-studio AWS NS delegation records with owner approval; added CNAME q-studio → piraticax.github.io. Root website and mail records were preserved.
- Public prerelease desktop-v1.1.1 has 36 assets, including both installers, 30 projects, combined library and qualification/checksum files.
- GitHub installer SHA-256 digests match data/config.json.
- Website HTTP response is 200. HTTPS is not ready: GitHub API says the certificate does not exist yet. Never bypass the browser certificate warning or collect personal details over HTTP.

## Qualification completed

- Five site unit tests and desktop/mobile browser checks passed.
- All 30 project archives imported and ran in an isolated packaged Desktop profile with results checked against the supplied references.
- Browser form tests intercepted submission traffic; they do not establish real email delivery.
- Desktop installers remain public previews. Read release notes and APP_QUALIFICATION.md for signing and Windows execution limitations.

## Required before enabling downloads

1. Wait for public DNS delegation caches to expire and GitHub to issue a valid certificate; enable HTTPS enforcement and verify normal HTTPS access.
2. Resolve FormSubmit delivery. Owner-only activation submissions timed out without acknowledgement. A targeted FormSubmit search in the owner mailbox showed no results. No receipt or activation is claimed.
3. Activate the receiver at info@qiris.in, verify a real owner-controlled download notification, then set data/config.json formActivated to true and publish. Until then the site deliberately blocks personal-data submission and gated downloads.
4. Confirm the operator privacy/grievance details and enforce the documented retention procedure. Technical controls do not establish legal compliance by themselves.

The notification form records a download request, not a completed download or installation. No visitor contact details are stored in this repository or browser storage.

## Follow-up qualification

- Downloaded both complete published installers and bell-coherence.qstudio.zip from GitHub Releases. Their byte counts and SHA-256 hashes match SHA256SUMS.json. ZIP integrity passed. This verifies artifact delivery, not the still-disabled notification-gated browser flow.
- Public Google DNS resolves the subdomain CNAME to piraticax.github.io and all four GitHub Pages addresses. GitHub's domain check still reports the prior non-Pages destination; removing and reattaching the custom domain did not clear that result. Certificate issuance remains pending; HTTPS enforcement was attempted and rejected by GitHub because no certificate exists.
- Standard form, AJAX and Safari owner-only notification tests did not produce an acknowledged submission. FormSubmit activation and delivery remain unverified. A replacement service requires the owner's account/terms acceptance; no replacement has been enabled.
- Added a production HTTPS-only submission guard, independent of provider activation. No contact details are sent by the site on plain HTTP.
