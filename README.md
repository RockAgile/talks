# Rock Agile Talks

Static hosting for Rock Agile slide decks. Served by GitHub Pages at
[decks.rockagile.io](https://decks.rockagile.io).

The main `/talks` listing lives on [rockagile.io/talks](https://www.rockagile.io/talks) (Squarespace,
one landing post per public talk). This repo is the hosting layer for the actual decks.

## Layout

```
.
├── CNAME                       decks.rockagile.io (custom domain for GitHub Pages)
├── index.html                  Landing page at decks.rockagile.io/ (lists public talks)
├── assets/                     Shared images (logo, etc.)
├── <slug>/index.html           One folder per talk. Deck lives at decks.rockagile.io/<slug>/
└── README.md
```

Every talk is a folder named with a URL-friendly slug. Its `index.html` is the deck itself
(usually a self-contained Reveal.js file).

## URL scheme

- `decks.rockagile.io/` → landing page (this repo's `index.html`)
- `decks.rockagile.io/<slug>/` → the deck for that talk

## Adding a public talk

1. Build the deck locally following `rock-agile-docs/build-system/standards/slide-deck-standards.md`.
2. Create a new folder in this repo, slug matches the talk (e.g., `refactor-that-wasnt-broken`):
   ```
   cp path/to/your-deck.html <slug>/index.html
   ```
3. Add the talk to the list in `index.html` (see the `<ul class="talks-list">` block; there's a
   comment showing the pattern).
4. Also create a matching post at `rockagile.io/talks/<slug>` in Squarespace with a full
   description, hero image, and a "View slides →" button linking to
   `https://decks.rockagile.io/<slug>/`.
5. Commit and push. GitHub Pages redeploys within a minute.

## Adding an unlisted talk

Same as above, minus steps 3 and 4:

1. Copy the deck to `<slug>/index.html`.
2. Commit and push.
3. Share `https://decks.rockagile.io/<slug>/` directly with whoever needs it.

Unlisted talks are hosted but not linked from anywhere on the public site. Anyone with the
URL can view. This is unlisted (like YouTube unlisted), not truly private — if you need real
access control, add auth (Cloudflare Access, Netlify Identity, etc.) separately.

## Deployment

GitHub Pages is configured to deploy from `main`. Any push to `main` triggers a rebuild.
Typical propagation is ~30 seconds, occasionally up to a few minutes.

## DNS

`decks.rockagile.io` is a CNAME record in Route 53 pointing to `rockagile.github.io`.
The `CNAME` file at the repo root tells GitHub Pages to serve this domain.

## Related

- `rock-agile-docs` (private) — document standards, slide-deck build system, and source
  materials. Decks are built there and copied here for publishing.
- `rockagile.io/talks` — the human-facing listing with rich descriptions per talk.
