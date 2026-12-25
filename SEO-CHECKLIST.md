# SEO checklist — every new Lucky Loops post (added 2026-12-25, gringo request)
Run before publish/push: `python3 ~/workspace/tools/seo-preflight/seo_preflight.py`
Fix every FAIL, re-run until 0 FAIL. Title-length WARN is acceptable (descriptive titles), never butcher keywords to silence it.
- Title unique, keyword first, `| Lucky Loops` suffix. Meta description 120–160 chars, unique, buyer value woven in; og/twitter/schema description mirror it.
- Canonical = own URL. og:type=article on posts. og+twitter title/description/image all present; og:image is a real hosted file (never data-URI, never 404).
- One H1. Article sections are H2 (not H3), sub-sections H3, footer headings H3 — no heading-level skips.
- Hero image first: loading=eager fetchpriority=high; every other img loading=lazy; all decoding=async, alt text describing the finished piece, honest AI-assisted label.
- Internal links: pillar + 4 related siblings (seo-cluster block), descriptive anchors, zero broken, no href="#", exact store CTA URL (never placeholder), price matches store.
- Post added to sitemap.xml + homepage card + count badge; robots/llms.txt/ads.txt untouched.
- Schema JSON-LD valid. Kit form once. No fake reviews/photos/testers.
- AdSense readiness (2026-12-25): privacy+cookie pages carry Google third-party-vendor/personalized-ads/opt-out disclosure — never revert to "no advertising" wording. ads.txt + homepage google-adsense-account meta stay. No "coming soon"/placeholder/under-construction pages, no click-the-ads language, no popups blocking content, sticky CTA stays gentle. New posts 800+ words where the topic allows; pillars/free patterns link out richly. Original text/images only, honest AI-assisted label, no fake reviews/testers/photos.
