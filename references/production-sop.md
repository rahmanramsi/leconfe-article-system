# Leconfe Article Production SOP

Owner model: 1 writer + 1 editor (SEO + brand QA)

## Workflow

1. **Brief**
   - Complete `templates/article-brief.md`.
   - Validate keyword, intent, persona, and proof assets.
   - Use `https://leconfe.com/docs/` as default primary source for technical proof.

2. **Hard Outline**
   - Complete `templates/outline.md`.
   - Every section must have one `Section Job`.
   - Every section must define `Opening Proof`.

3. **Draft**
   - Draft from outline only.
   - Start sections with concrete proof, then explanation.
   - For TOFU articles, a short personal committee scenario can be used before the reframe sentence (optional).
   - For WordPress-targeted drafts, keep ordered lists as one continuous sequence (avoid mixing numbered lines with top-level bullet lines in the same list block).

4. **SEO Edit**
   - Run `templates/seo-gate-checklist.md`.
   - Fix title/meta, intent match, link structure, and snippet quality.

5. **Brand Lint + Voice/Proof Review**
   - Run `templates/brand-qa-rubric.md` and `templates/voice-proof-gate-checklist.md`.
   - Remove banned patterns and unsupported claims.
   - Confirm each technical claim references the most relevant Leconfe documentation page.

6. **Publish**
   - Run `templates/publish-checklist.md`.
   - Confirm CTA placement and indexability.
   - For WordPress, always use the `wordpress-publisher` skill: connect → category/tag selection → convert to Gutenberg → draft preview → publish/update → verify live.
   - For WordPress publish/update, always record the resulting `post ID` in the publishing handoff/tracker so future updates target the exact post.
   - Remove internal-only blocks from production body (Source Notes, QA notes, or draft metadata bullets).
   - Keep source references in a separate internal notes file.
   - Set Yoast SEO metadata before publish via manual WP editor input (Leconfe does not provide Yoast REST write API).
   - In every publishing handoff/update, explicitly inform requester that Yoast fields are manual.

## Exit Criteria (Mandatory)
An article can be published only if:
- SEO Gate = PASS
- Voice/Proof Gate = PASS
- Brand QA score ≥ 14/18 with no zero on Fact Integrity
- WordPress preview check = PASS (for WP publishing flow)

## Throughput Target
- 3 articles per week
- Suggested mix/week: 2 TOFU + 1 BOFU

## Weekly Cadence (Suggested)
- Monday: planning + briefs
- Tuesday-Wednesday: drafting
- Thursday: SEO + voice/proof QA
- Friday: publish + internal link updates

## 90-Day Calendar Framework
- Window: 13 weeks
- Cadence: 3 articles/week
- Total target: 39 articles
- Default mix: 70% TOFU, 30% BOFU

### Weekly Slot Model
- Slot A: TOFU
- Slot B: TOFU
- Slot C: BOFU

### Topic Allocation Rules
- TOFU topics → glossary, process, operational questions.
- BOFU topics → workflow adoption, comparison, decision-stage queries.
- Every week should include at least one internal-link opportunity to prior published posts.

### Planning Gate per Week
- 3 briefs approved.
- 3 hard outlines approved.
- 3 articles pass SEO + Voice/Proof gates.
- Performance tracker updated.
