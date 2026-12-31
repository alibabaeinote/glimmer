# Privacy, safety and release policy
Glimmer is intimate. The following applies to any build, including public beta.

## Data boundary
Journal content is stored in the browser localStorage on the current origin. It isn't sent by this app to a server. Website hosting/access logs can contain ordinary request metadata. Anyone with access to the same browser profile may see its records; localStorage is not encrypted or an authentication mechanism. Data may disappear if cleared or evicted. Export backup and keep it private. Public code/build contains no actual private entries and no user-supplied licensed assets without permission.
Design-system samples are fictitious and never touch journal storage. Separate preview and production origins. Do not copy user localStorage, exported journal, private workspace paths, credentials, personal historical notes, or account IDs into a public repository.
## Threat model / security tasks
- DOM XSS through title, detail, backups or generated labels → sanitize/escape and validate identifiers, quote data attrs, render user strings as text. Add regression tests; review every new dynamic HTML insertion.
- Corruption/sharing/edit conflicts → reject invalid backup, never replace existing IDs silently, preserve historical values; test failed writes and recovery.
- Shared-device exposure → clearly describe device-local access, no claim of encrypted vault.
- Third-party scripts/font CDN → avoid third-party runtime on journal; vendor licensed assets with attribution. Review dependency/license before adding.
- Future auth/session/DB: cross-account data access, IDOR, stale sessions, credential leakage, deleted-record resurrection; authorize every record read/write server-side; test wrong-user access, logout, sync conflict, account deletion, migration and rollback before launch.
## Public launch requirements
Explicit owner approval for public content, no data copied, no secret/private references, fonts and icons license verified, prototype branding checked, valid deployment URL and smoke test. Consent before user analytics or research data collection; data minimization. Explain not medical advice or emergency service; do not infer diagnosis.
