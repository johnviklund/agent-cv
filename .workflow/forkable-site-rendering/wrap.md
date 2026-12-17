Command: workflow wrap forkable-site-rendering
Created: 2026-10-19
Base: 3a2e98aefa461836ace24f3666fc8097f118d10d
Inputs: review.md @ 3a2e98aefa461836ace24f3666fc8097f118d10d
Status: done

## Outcome
Pages, discovery files, Worker prompts and browser copy now come from the owner's `site.json` and identity, built into `build/site`. John's published output is proven unchanged by the golden diff, with nine recorded technical exceptions. Live deployment and owner-driven PDF/OG content stay out of scope.

## Shipped
T1 4a0dbf8 · T2 7bab3ad · T3 ba69a40 · T4 4513046 · T5 8d687e9 · T6 4f1e3f3 · C1-T1 d4e7540 (red 3593336) · C1-T2 5906875

## Review
Ship as-is after 2 cycles; cycle 1 P1s C1-1 and C1-2 were fixed. Cross-vendor: writer Opus 5.5, reviewer GPT-6 Astra.

## Final checks
`npm run check` 249 passed, 1 skipped; `npm run build` passes. Shortcut grep clean. No PRODUCT.md, ROADMAP.md or TODO.md exist; design.md already names `build/site/tokens.css`.

## Deferred
None. A `verify.create` for repeatable browser coverage was recommended by review.

## Receipts
receipts/ (t6, c1 patch, c1/c2 review) · screens/T6-* · notes/ (audit, verification) · scripts/ (one-off generators, left in place)
Learnings: 1 routed to memory/validate-both-schema-bounds.md. Eval cases: 0.
Retired: none — the one-off generators are run history and nothing else is superseded.
