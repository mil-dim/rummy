# Platform legal pages — release checklist

Draft English pages in public/ are shared across platforms. Preserve /privacy and /terms for existing OAuth configuration, and serve both extensionless and .html URLs. Do not submit store declarations until verified.

## Caddy on do01

Copy the four reviewed HTML files and legal.css from the same release into a dedicated read-only static directory (example /srv/tabletop-legal). Integrate the following into the existing games.milenid.com site, before its catch-all reverse proxy. This is an example, not a replacement for the live configuration.

```caddy
@legal path /privacy /terms /privacy.html /terms.html /delete-account.html /support.html /legal.css
handle @legal {
    root * /srv/tabletop-legal
    try_files {path} {path}.html
    file_server
}
```

The dedicated legal.css is independent of the game stylesheet. Validate Caddy config before reload; retain existing TLS, security headers and WebSocket proxy. Verify all six legal URLs return HTTP 200 without login, including during backend maintenance, and verify game connectivity. Deploy only reviewed files, not the repository or runtime data.

## Before publication

- Confirm operator legal name and verify the monitored support/privacy mailbox support4games@milenid.com can receive and reply to requests.
- Confirm age eligibility and applicable child safety requirements; align actual app controls and store audience.
- Implement in-app account deletion initiation and verified external request handling; test removal of account, sessions, ratings, identifiable usage and match records, feedback, backups and active sessions. Existing score-store does not implement account deletion. Document actual retention and exceptions, including backup rotation and request handling deadlines. Do not claim automated deletion exists.
- Verify production configuration, AI providers, logging, data recipients, retention and international privacy requirements. Complete Google Play Data Safety and Apple disclosures based on actual behavior.
- Translate reviewed legal text into Bulgarian and Spanish and localize navigation.
- Confirm app IP/licenses and obtain legal review as appropriate.
- Do not deploy these drafts or submit their URLs until the above applicable blockers are resolved.
