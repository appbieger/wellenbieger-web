# 0001. Translate the privacy policy into English

- Status: Accepted
- Date: 2026-12-29

## Context

The web-kit standards let English pages link to the German legal pages. The English app and its App Store page link to the privacy policy too, and readers there may not understand German.

## Decision

- `en/privacy.html` is an English translation of `datenschutz.html` and links to it. It says that the German version applies if the two differ.
- The controller's details still come from web-kit (`verantwortlicher.de`). The rest of the shared text is translated in this repository, because web-kit has no English version.
- The legal notice stays German only.

The operator approved this deviation on 2026-12-29.

## Consequences

- Whoever changes `datenschutz.html` changes `en/privacy.html` in the same commit. A change of `legal/datenschutz.de.html` in web-kit needs one here, too, and nothing checks that.
- If more sites need it, the translation moves to web-kit.
