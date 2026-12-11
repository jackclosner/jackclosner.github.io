# Repository Maintenance Instructions (`jackclosner.com`)

This repository (`jackclosner/jackclosner.github.io`) publishes Jack Closner's personal website at `https://jackclosner.com/`.

## Mandatory SEO & AI Crawler Maintenance Checklist

Every time you edit content, add/remove a page, or update Jack Closner's bio, credentials, work experience, or public profile links, verify and update all of the following before committing:

1. **`sitemap.xml`**:
   - Update `<lastmod>` (format `YYYY-MM-DD`) for every modified public HTML page.
   - Add `<url>` entries for any newly added public HTML pages and remove entries for deleted pages.
2. **`llms.txt`**:
   - Keep the root Markdown summary (`https://jackclosner.com/llms.txt`) accurate whenever bio details, certifications (e.g., ASE credentials), work experience, pages, or verified public profile links change.
3. **HTML Head Metadata & Structured Data (`index.html` and any new HTML pages)**:
   - Keep `<title>` (featuring "Jack Closner"), `<meta name="description">`, `<link rel="canonical">`, OpenGraph (`og:*`, `profile:*`), and Twitter Card tags up to date and consistent with visible page copy.
   - Keep the `schema.org` `ProfilePage` + `Person` JSON-LD (`<script type="application/ld+json">`) in sync with Jack's current `jobTitle`, `worksFor`, `hasCredential`, `image`, and verified `sameAs` URLs.
   - Validate JSON-LD parses as valid JSON after every edit.
4. **`robots.txt` & IndexNow Key**:
   - Keep search engine and major AI crawler rules (`Googlebot`, `Google-Extended`, `bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `Claude-SearchBot`, `Applebot`, `Applebot-Extended`, and `*`) allowing `/` while disallowing any `/staging/`, `/test/`, or `/drafts/` paths, and keep `Sitemap: https://jackclosner.com/sitemap.xml`.
   - Do not delete or rename the root IndexNow verification key file (`3ae77674b66d75f1a33d70fd7d460e75.txt`).

## Repository & Git Conventions
- Preserve LF line endings on all text files.
- Never commit using `kclosner@capsher.com` (use repo-local `Kyle Closner <271617144+kyleclosner@users.noreply.github.com>`).
- Never commit secrets, tokens, or private personal contact details (home address, phone number, private email).
- `jackclosner/jackclosner.github.io` is a **PUBLIC** repository — always verify diffs and obtain explicit confirmation before pushing to `origin/main`.
