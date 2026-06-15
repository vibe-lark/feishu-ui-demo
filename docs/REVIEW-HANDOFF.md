# Feishu Prototype Review Handoff

Status: ready for human visual acceptance and handoff, not product-complete.

Use this file as the review entry point. The implementation is in `/Users/bytedance/Documents/feishu-prototype`; `/Users/bytedance/Documents/desktop` is only used as auditable source evidence, not as a runtime dependency.

Last refreshed: 2026-05-31 02:38 CST.

## What To Open

1. Open `.scratch/high-fidelity-feishu-im-redesign/review-side-by-side.html` for a local side-by-side review page.
2. Run `pnpm dev` from `/Users/bytedance/Documents/feishu-prototype`.
3. Open `http://127.0.0.1:5173/` for interactive review.
4. Compare:
   - Real reference: `feishu_real.jpeg`
   - Current default IM screenshot: `prototype-screenshot.png`
   - Todo support screenshot: `todo-screenshot.png`
   - Profile support screenshot: `profile-screenshot.png`

## What Is Proven By Gates

- `pnpm validate:review` passed on 2026-05-31 after the latest Chrome composer gap fixes and handoff refresh.
- `pnpm validate:source`: 2 files / 5 tests.
- `pnpm test`: 23 files / 120 tests.
- `pnpm typecheck`: passed.
- `pnpm build`: passed with only the existing Vite chunk-size warning.
- `pnpm validate:prototype`: passed and regenerated the three screenshots.

Latest visual rejection coverage:

- Right-bottom composer shape: default composer is measured at compact Feishu-like height with editor/tool/send controls vertically centered.
- Chrome composer width: `.imComposer` must align to `.chatMessages` left and width rather than keeping the source 20px horizontal inset.
- Chrome composer height/bottom: `.imComposer` must sit directly between `.chatMessages` and `.imChatMain` bottom with `margin-bottom: 0`, and in the compact 859x863 Chrome viewport must be sticky at viewport bottom.
- Chrome composer internal gap: `.imComposerInput`, editor kit, toolbar, and right actions must sit inside the outer composer frame without visible internal padding/border gaps.
- `沃尔沃的ai包多少钱`: the continuation bubble is measured against the previous self-message bubble and must align within 2px.
- Feed grouping labels: `消息` / `标签` / `未读` / `云文档` must share the same left text column within 2px.
- Universal Pin slim strip: default state must not render `.itemContent.allPinItem`; the invisible `allPinButton` click target remains available for the sidebar.
- Message stream: default conversation must start at the latest visible content while preserving vertical scroll support when the stream overflows.

The source gate verifies both directions of the source boundary:

- Extracted Feishu slices have `@source`, `@extraction`, and `@adaptation` headers pointing at existing desktop files.
- Runnable prototype TS/TSX files do not directly import `/Users/bytedance/Documents/desktop`, `apps/`, `larklets/`, `packages/lark-*`, `@lark/*`, or `@byted/lark*`.

## Handoff Readiness

The next owner can pick this up without chat history if they read the review pack below and run `pnpm validate:review`. The key implementation decisions are documented in `README.md`, this handoff, the 2026-05-31 completion audit, and `src/extracted/feishu/README.md`.

Do not ask the next owner to infer source reuse from visual similarity. The auditable source boundary is the `src/extracted/feishu/` layer plus DOM/source markers plus `validate:source`.

## What To Judge Manually

Accept only if the current `prototype-screenshot.png` is credible enough for the intended customer-facing prototype use under the documented standalone/runtime boundaries.

If rejecting, list concrete visual differences against `feishu_real.jpeg`. Do not reject with generic "not like Feishu" wording; the next iteration should be able to turn each difference into a RED/GREEN slice.

## Review Pack

- Visual/fidelity contract: `.scratch/high-fidelity-feishu-im-redesign/reference-contract.md`
- Side-by-side visual review page: `.scratch/high-fidelity-feishu-im-redesign/review-side-by-side.html`
- Full review notes: `.scratch/high-fidelity-feishu-im-redesign/final-review.md`
- Completion readiness audit: `.scratch/high-fidelity-feishu-im-redesign/completion-readiness-audit-2026-05-31.md`
- Source mapping: `.scratch/high-fidelity-feishu-im-redesign/real-source-mapping.md`
- Source extraction index: `src/extracted/feishu/README.md`
