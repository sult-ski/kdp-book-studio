# Contributing to KDP Book Studio

Thank you for helping make paperback preflight more accurate and accessible.

## Local setup

Use Node.js 24 LTS and npm. From the repository root:

```sh
npm ci
npm run dev
npm test
npm run build
```

## Changes and review

- For a bug, include expected and actual behavior, browser and operating system, and steps to reproduce it. Use a synthetic PDF or a file you have permission to share; never post an unpublished manuscript or personal data.
- For changes to KDP rules, cite the relevant official Amazon help page and update `src/config/kdp-specs.json` with the source and verification date. Do not hard-code rule values elsewhere.
- Preserve client-side processing, offline behavior, and the distinction between verified and best-effort checks. Keep the engine independent of the DOM.
- Keep pull requests focused and include regression tests for changed checks. Run the commands above and report any failures honestly. For UI changes, include a mobile and desktop browser check.
- Ask the maintainer before introducing dependencies or major architectural changes. Do not include generated assets, credentials or private PDFs in commits.

For security concerns, follow [SECURITY.md](SECURITY.md). By submitting a contribution, you agree that it is provided under the repository's [MIT license](LICENSE).
