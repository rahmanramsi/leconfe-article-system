# WordPress Publishing Guideline (via `wordpress-publisher`)

## Purpose
Use this workflow when creating or updating posts directly on WordPress with REST API + Gutenberg blocks.

## Skill Rule (Mandatory)
- Always execute WordPress publishing tasks using the `wordpress-publisher` skill.
- Do not use ad hoc/manual API payload flows outside this skill unless there is a documented blocker.

## Required Credentials
- WordPress site URL
- WordPress username
- WordPress application password (not regular password)

## Standard Workflow
1. **Connect** — test REST API authentication; verify role can create/update posts.
2. **Analyze Categories** — load categories from target site; choose best-fit. Create new category only with explicit approval.
3. **Generate SEO Tags** — generate primary, secondary, and long-tail tags from article content; create/get tags in WordPress and map to tag IDs.
4. **Convert Content** — convert markdown to Gutenberg block format. Confirm headings, lists, tables, images, and links render as blocks.
5. **Preview as Draft** — create draft first; validate preview rendering and structure before publish/update.
6. **Publish or Update** — supported statuses: draft, publish, future, pending, private.
7. **Verify Live Post** — check final URL, status, category, tags, and block rendering. Confirm CTA link and metadata are intact.
8. **Record Post ID (Mandatory)** — after `publish` or `update`, record `post ID` immediately. Minimum fields: `post ID`, `URL`, `slug`, `status`, update date. Save in publishing tracker so next update uses exact post target.

## Ordered List Continuity Rule (Mandatory)
- Do not mix one ordered-list sequence with top-level bullet lines in the same block.
- For detailed points inside numbered steps, use one of these patterns:
  - keep details inline in the numbered item after `:`
  - split details into a separate paragraph below the list
- Before creating draft, ensure ordered steps stay sequential (`1, 2, 3, ...`) in preview.

## Preview Validation (Mandatory)
- Title renders correctly
- H2/H3 structure renders correctly
- Tables/lists/code/images render correctly
- Ordered list numbering is continuous and does not reset unexpectedly
- Internal/external links are clickable
- Category and tags are assigned correctly
- Excerpt/meta summary is present
- Built-in post TOC is not duplicated when site already uses TOC widget

## TOC Policy (Avoid Duplicate TOC)
- If the site already has a TOC widget in layout/sidebar/template, do not publish an extra TOC inside post body.
- Remove/disable TOC blocks or shortcodes in post content (e.g., `[toc]`, `wp:table-of-contents`, plugin-specific TOC blocks).
- If a plugin auto-inserts TOC globally, disable auto-insert for `post` type and keep only the existing widget TOC.
- In Gutenberg/TOC settings, enable: `Disable the automatic insertion of the table of contents` for posts that already use widget TOC.

## Update Existing Post (Important)
- Use recorded `post ID` as primary reference before editing.
- Pull and review existing title, slug, taxonomy, and canonical behavior first.
- Preserve URL slug unless a deliberate SEO migration is planned.
- Update content blocks without breaking existing links and references.
- Re-verify the live page after update.

## Error Handling
- 401: invalid username/app password
- 403: insufficient permissions (needs Editor/Admin)
- 404: wrong endpoint/site URL or REST API unavailable
- 400: invalid category/tag ID or payload shape
- 500: server-side issue; retry and check WP logs

## Yoast SEO Integration
Use Yoast metadata on every production post:
- SEO title
- Meta description
- Focus keyphrase
- Slug

### API Policy (Leconfe)
- Current policy: treat Yoast fields as **manual-only** because the required Yoast REST write API is not available on `leconfe.com`.
- Do not rely on REST payload attempts for Yoast fields (`_yoast_wpseo_title`, `_yoast_wpseo_metadesc`, `_yoast_wpseo_focuskw`).
- Keep API-managed fallback fields updated: `title`, `slug`, `excerpt`.
- Fill Yoast panel manually in WordPress editor before publish.

### Fallback Mapping (Manual Yoast Workflow)
- `SEO title` → use post title pattern + Yoast title template
- `Meta description` → use post excerpt
- `Focus keyphrase` → set manually in Yoast sidebar/panel

## Non-Negotiable Rules
- Always preview draft before publish.
- Always record WordPress `post ID` after publish/update for future revisions.
- Never use regular WP password; use application password.
- Never publish without validating Gutenberg render integrity.
- Keep CTA contextual, not generic.
- Always inform the requester that Yoast fields must be updated manually in the WP editor.
