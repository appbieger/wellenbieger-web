# WellenBieger website

Landing page for WellenBieger (https://github.com/appbieger/wellenbieger-app), published with GitHub Pages at https://wellenbieger.com/.

This site follows the appbieger website standards: https://github.com/appbieger/web-kit/blob/v1/STANDARDS.md (kit version 1). Read them at the start of every session. Rules in this file only add to them.

## Site-specific rules

- Before the first release, describe only the MVP from the app's `docs/roadmap.md`, marked as in development. After it, describe only released features. `IDEAS.md` never appears on this page.
- Keep the German page (`index.html`) and the English page (`en/index.html`) in sync in the same commit.
- Keep the German privacy policy (`datenschutz.html`) and its English translation (`en/privacy.html`) in sync, too, see [ADR 0001](docs/adr/0001-translate-the-privacy-policy.md).
- Preview locally with the legal texts: `../web-kit/scripts/preview.sh .` (with web-kit cloned next to this repository).
