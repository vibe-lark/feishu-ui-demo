# High-fidelity Feishu IM reference contract

## Hard reference

- Default presentation opens directly into an IM window, not a dashboard/workbench.
- The first viewport has a Feishu-like vertical structure: global app rail, IM sub-navigation, feed list, chat main area.
- Chat main contains compact header, resource tabs, dense message stream, and bottom composer.
- Feed list is dense and data-rich: avatar, title, digest, timestamp, tag, unread badge, active state.
- Message stream supports self/other messages, quoted replies, reactions, reply count, time divider, reference rows, and bot/action rows.
- Default presentation must not show prototype metadata, AI editing controls, PRD labels, script panel, or workbench navigation.
- There is no right-side group info panel in the default view.

## Soft reference

- macOS window chrome and exact native side rail icon set are inspiration, not mandatory for the standalone browser prototype.
- Exact avatar images, user names, and group data can vary by customer profile.
- Exact Feishu watermark/background texture is not required, but the page should avoid a flat dashboard-card feel.
- Production hover/active animation timing can be approximated with local CSS.
- Todo and Profile are allowed as secondary support surfaces if they are reachable from IM context without becoming default navigation cards.

## Out of scope

- Importing or running production desktop packages.
- Real Feishu account, message sending, file upload, cloud document, or Todo API integration.
- Pixel-perfect replication of every native icon, avatar, watermark, menu, and scrollbar detail.
- Multi-tenant authentication, native window controls, and Lark runtime integration.

## Screenshot acceptance checklist

- Global rail, IM sub-navigation, feed list, chat header, message stream, and composer are visible.
- Message stream has enough real-looking content to avoid a blank canvas impression.
- Feed active row matches the visible chat header and message content.
- Resource tabs are compact and visibly selected.
- Composer is bottom-aligned, compact, and includes common message controls.
- No prototype metadata, AI editing panel, script controls, or workbench labels are visible.
- No obvious text overlap, collapsed region, or unbounded horizontal overflow is visible at 1440px desktop width.

## Geometry reference at 1920x1050

Measured from `feishu_real.jpeg` and encoded as approximate browser validation bounds. These are not pixel-perfect requirements; they prevent the prototype from drifting back into a generic workbench layout.

| Region | Real reference target | Current automated bound |
| --- | --- | --- |
| Global app rail | x 0, width 180 | width 180 ± 2 |
| IM sub-navigation | x 180, width about 190 | x 180 ± 4, width 190 ± 6 |
| Feed list panel | x about 370, width about 402 | x 370 ± 8, width 402 ± 10 |
| Chat main panel | x about 772, fills remaining 1148px | x 772 ± 10, width 1148 ± 12 |
| Chat header | height about 72 | height 72 ± 4 |
| Message stream | starts directly below header | y 72 ± 4 |
| Composer | bottom-aligned, compact simple editor around 52px high | y 978 ± 10, height 52 ± 8 |

Executable contract: `src/prototype/feishuReferenceGeometry.json`.

## Current reference assets

- Real reference: `feishu_real.jpeg`
- Latest prototype screenshot: `prototype-screenshot.png`
- PRD: `.scratch/high-fidelity-feishu-im-redesign/PRD.md`
