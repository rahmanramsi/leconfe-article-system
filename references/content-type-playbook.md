# Leconfe Content-Type Playbook

## 1) Technical Guide
Use for: workflow tutorials and "how to" queries.

Structure:
- Open with a concrete problem signal and what the reader will get.
- Add one real chaos scenario line from organizer operations.
- Show concrete steps, commands, UI actions, or outputs.
- Add one reframe sentence that shifts thinking from feature list to workflow continuity.
- Close with actionable next steps.

Required elements:
- At least one workflow example.
- At least one internal doc/blog link.
- One short "why most systems fail" block (workflow-based, not hype).
- Primary CTA: contextualized "Get Started Free" line tied to article pain/benefit.

## 2) Essay / Opinion
Use for: strategic perspective and ecosystem commentary.

Structure:
- Open with tension or contradiction.
- One argument thread per section.
- Every opinion must be tied to evidence.

Required elements:
- At least two factual anchors.
- No motivational filler.
- CTA only after argument is complete.

## 3) Product Update
Use for: release notes and feature impact.

Structure:
- Open with concrete change.
- Explain organizer impact.
- Show how to use it in workflow.
- End with CTA.

Required elements:
- Version/feature anchor.
- Before/after impact statement.
- Source link to release or docs.

## 4) SEO Funnel Mapping
- TOFU (70%): definitions, best practices, process education.
- BOFU (30%): platform comparison, product workflow, adoption intent.

## Overlap Risk Workflow
Before writing, verify against existing posts on `https://leconfe.com` (REST API, `status=any`):

- **Exact-match check** — if the exact title exists, do not duplicate.
- **Risk levels**:
  - **High**: a published post already covers the topic directly. Proceed only with a strict differentiation angle (e.g., "operations policy edition" vs generic guide).
  - **Medium**: adjacent posts cover related concepts. Differentiate by audience job, artifact type (checklist, matrix, decision framework), or scope.
  - **Low**: no near matches. Proceed normally.
- **Differentiation options**:
  - Convert concept article → operational checklist artifact.
  - Convert listicle → decision matrix or framework.
  - Narrow scope by stakeholder (e.g., "for academic committees" not "for everyone").
- **Internal linking** — link out from new article to existing related posts as background reading; this prevents cannibalization.
- **Output** — when overlap is non-trivial, produce a short risk note: `docs/editorial/WEEK<N>_OVERLAP_NOTE_<YYYY-MM-DD>.md` listing planned title, closest existing posts, risk, differentiation rule, and suggested slug.
