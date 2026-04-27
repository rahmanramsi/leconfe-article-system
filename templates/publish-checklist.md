# Publish Checklist

## Pre-Publish Gates
- [ ] SEO Gate = PASS
- [ ] Voice/Proof Gate = PASS
- [ ] Brand QA score meets threshold (≥ 14/18, no zero on Fact Integrity)

## Content Integrity
- [ ] All factual claims are source-backed and verifiable.
- [ ] Technical claims are backed by relevant pages from https://leconfe.com/docs/.
- [ ] No banned patterns remain.
- [ ] Section flow follows hard outline.
- [ ] Internal-only sections are removed from production body (Source Notes, QA notes, draft metadata).

## Experience
- [ ] Intro delivers concrete value on first screen.
- [ ] Headings are scannable and intent-aligned.
- [ ] Internal links are valid.
- [ ] Primary CTA "Get Started Free" is present and context-fit.
- [ ] CTA line references article pain/benefit (not generic standalone button text).

## Technical
- [ ] Metadata complete (title, description, slug).
- [ ] Canonical/index settings correct.
- [ ] Images/visuals have alt text when used.
- [ ] Yoast SEO fields are set (SEO title, meta description, focus keyphrase), via API or editor panel.

## WordPress Publisher Flow (When publishing to WP)
- [ ] Application password auth works (REST API connection test).
- [ ] Category selected from live WP categories (or approved new category).
- [ ] SEO tags generated and mapped to WP tags.
- [ ] Content converted to Gutenberg blocks.
- [ ] Draft preview rendered correctly (headings, lists, tables, links, images).
- [ ] Ordered-list numbering stays continuous in preview (no reset to `1` in the middle of the same sequence).
- [ ] Mixed list formatting fixed before publish (no top-level bullet lines inside a numbered sequence block).
- [ ] If TOC widget exists, Gutenberg/TOC option `Disable the automatic insertion of the table of contents` is enabled.
- [ ] Post status set correctly (draft/publish/future/update).
- [ ] Live post verification completed after publish/update.
- [ ] WordPress `post ID` recorded after publish/update (with URL, slug, status, date).
- [ ] If Yoast REST fields are unavailable, excerpt/slug fallback is synced and Yoast panel is filled manually before publish.

## Post-Publish
- [ ] URL submitted for indexing.
- [ ] Added to internal link map.
- [ ] Logged in weekly performance tracker.

Publisher:
Date:
