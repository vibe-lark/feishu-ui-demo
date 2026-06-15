# Final Presentation Review

Status: ready-for-human-re-review
Date: 2026-05-31

This is the current review packet for the source-extracted Feishu prototype. It does not claim final acceptance; human review is still required.

## Review Artifacts

- Local review command: `pnpm dev`, then open `http://127.0.0.1:5173/`. The current execution environment may reclaim detached background servers, so treat the URL as live only after the command is running in a terminal.
- Real reference: `feishu_real.jpeg`
- Default IM screenshot: `prototype-screenshot.png`
- Todo support screenshot: `todo-screenshot.png`
- Profile support screenshot: `profile-screenshot.png`
- Reviewer handoff: `.scratch/high-fidelity-feishu-im-redesign/REVIEW-HANDOFF.md`
- Side-by-side visual review page: `.scratch/high-fidelity-feishu-im-redesign/review-side-by-side.html`
- Source mapping: `.scratch/high-fidelity-feishu-im-redesign/real-source-mapping.md`
- Completion audit: `.scratch/high-fidelity-feishu-im-redesign/completion-audit-2026-05-29.md`
- Completion readiness audit: `.scratch/high-fidelity-feishu-im-redesign/completion-readiness-audit-2026-05-31.md`
- Source extraction index: `src/extracted/feishu/README.md`

## Automated Result

Latest verified commands:

- `pnpm validate:source`: passed; verified extracted slice headers, desktop source paths, and the absence of direct desktop workspace runtime imports.
- `pnpm validate:prototype`: passed; generated `prototype-screenshot.png`, `todo-screenshot.png`, and `profile-screenshot.png`.
- `pnpm test`: passed, 23 test files and 120 tests.
- `pnpm typecheck`: passed.
- `pnpm build`: passed, with the existing Vite chunk-size warning.

Single full review gate:

- `pnpm validate:review`: passed; runs source provenance, full tests, typecheck, build, and browser screenshot validation in sequence. The current gate also verifies layout tuning CSS-variable markers on the App/IM shells, rejects layout controls leaking into presentation screenshots, checks the active app-rail more affordance, checks the source-backed feed header efficiency-board cluster, checks the default QuickSwitch has no reference-inaccurate shortcut unread badges, checks the selected feed row has no reference-inaccurate unread badge or `公开` tag while other rows keep source-backed unread/tag projections, checks the source-backed ChatHeader user/bot counts, rejects inline group title tags and group ChatterDescription in the default header, checks the compact consecutive self-message row and the `沃尔沃的ai包多少钱` continuation alignment, checks the left text column for `消息` / `标签` / `未读` / `云文档`, checks the active source-backed message toolbar/timestamp projection, checks the source-backed composer screenshot tool and more-panel upload path, checks the reference composer placeholder plus compact composer height/vertical centering in the default group stream, checks `.imComposer` aligns to `.chatMessages` width and bottom, checks compact Chrome sticky-bottom behavior, checks composer internals have no visible padding/border gap, checks the default slim Universal Pin strip does not render `.itemContent.allPinItem`, and checks message stream scroll behavior.

## Local Review Steps

1. Run `pnpm dev` and open `http://127.0.0.1:5173/`.
2. Compare the default IM surface against `feishu_real.jpeg` and `prototype-screenshot.png`.
3. Check source trust with the rendered DOM markers: critical reused/adapted surfaces should carry `data-feishu-source`, `data-feishu-style-source`, or `data-icon-source="desktop:..."`; local customer content should carry explicit `data-prototype-adaptation` markers.
4. Use the app rail `任务` entry to inspect Todo, or the chat participant/profile affordance to inspect Profile; compare with `todo-screenshot.png` and `profile-screenshot.png`.
5. Decide whether to accept this candidate or list concrete remaining differences.

## Source-Extraction Evidence

The current candidate addresses the previous rejection reasons as follows:

- Real desktop source evidence: critical surfaces are under `src/extracted/feishu/` with `@source`, `@extraction`, `@adaptation`, and rendered `data-feishu-*` markers.
- Provenance gate: `src/extracted/feishu/sourceProvenance.test.ts` verifies every non-test extracted TS/TSX/LESS slice has source/extraction/adaptation headers and that each `@source` file exists in `/Users/bytedance/Documents/desktop`. It also scans non-test runtime TS/TSX import specifiers and rejects direct desktop workspace imports, keeping the prototype standalone rather than coupled to the desktop repo at runtime.
- QuickSwitch: default IM renders the source-backed QuickSwitch shell, Draggable wrappers, BaseShortcutCard, AvatarWithBadge/LarkChatAvatar image boundary, fold/expand behavior, and 34-item reference-density profile data. The default Customer Profile shortcut grid intentionally has no red unread badges, matching `feishu_real.jpeg`; feed-row unread badges remain source-backed and separately verified.
- App rail: the active `消息` row now projects the reference screenshot's compact right-side `...` affordance with `tenant-list/MoreButton.tsx#MoreBoldOutlined` provenance and an explicit standalone adaptation marker; local customer app rows remain marked local and do not claim desktop icons.
- Feed header: the default `消息 + 3/3` header is now rendered through the desktop `FeedMainHeader`, common message Header, `EntryV1`, `EntryIcon`, and `selectEntryText` provenance chain; browser validation measures that the efficiency entry stays grouped beside the title.
- Feed navigation alignment: after the latest visual rejection, the `消息` / `标签` / `未读` / `云文档` text column is browser-measured to stay within a 2px range. The fix is limited to the extracted feed-navigation spacing layer and does not change Customer Profile data.
- Feed rows: the selected `知识官核心需求` row now matches the reference screenshot by omitting the right-side unread badge, omitting the inline `公开` tag, and rendering digest `何雨桐：@许嘉明 29.7`. The visible `Hermes Agent 飞书体验互助群`, `飞书客户推荐团`, and `AIO All-in-one Sandbox 用户群` rows now use reference-like digests while still rendering through the extracted FeedCard contract; `飞书客户推荐团` also intentionally omits the red unread badge while preserving its `公开` tag and mention-avatar projection. The lower feed now continues with `神秘小分队` / `[AgentBuddy]` rows after `Aime 内测交流群`, avoiding the blank lower feed area that diverged from the real screenshot. This is Customer Profile data alignment, not a change to the source-backed FeedCard shell.
- Chat header counts: the selected conversation title-side metadata now renders source-backed user count `5` and bot count `3` through desktop `header-meta/user-count/index.tsx` / `header-meta/bot-count/index.tsx` shell classes and icon provenance. The bot count is Customer Profile data, not production store/runtime state.
- Chat header actions: the default right-operator row now matches the reference screenshot's top-level actions by showing source-backed search, VC, add-member, date/calendar, and more controls. The settings gear is no longer a top-level default action; it remains available through the source-backed `更多操作` collapsed menu and still opens the extracted group setting sidebar.
- Chat header title tags: the default group header now follows the reference custom-tag-group path and does not render inline `公开` beside the title. The extracted ChatTags/TagGroup source boundary remains documented for future non-default states, but the default screenshot keeps the title row to title plus user/bot counts.
- Chat header subtitle: default/group conversations now hide ChatterDescription according to desktop `header-meta/chatter-description/index.tsx#shouldRender(chat.isGroup)`. P2P/direct conversations still use the source-backed class shell for Customer Profile subtitle data, with Tooltip/Button/profile routing/analytics/TextContainLink runtime explicitly out of scope.
- Message avatars: default `何雨桐` rows now use the local `portrait-blue` Customer Profile avatar visual with `data-avatar-style="reference-blue-round"`, closer to the blue round portrait in the reference screenshot, while still rendering through extracted `LarkChatterAvatar` / `biz-avatar` image boundaries and keeping production avatar services out of scope.
- Universal Pin top-nav: the source-backed `.chatHeaderNav` / `ChatUniversalPin/top-nav` projection remains mounted and opens the `Pin 消息` sidebar, but the default presentation now uses `data-prototype-visual-state="reference-slim-strip"` so the screenshot shows the slim gray strip from `feishu_real.jpeg` instead of expanded pin preview cards.
- Universal Pin slim strip follow-up: the default reference-slim state no longer renders `.itemContent.allPinItem`; the source-backed invisible `.allPinButton` target remains so the sidebar path is still reviewable.
- Icons: `src/extracted/feishu/icons/provenance.ts` plus `iconProvenance.test.tsx` require claimed `desktop:<source>#<icon>` markers to point at real desktop files containing the icon name. Local customer app icons are explicitly marked `local-customer-app`, not desktop icons.
- Layout: `scripts/validate-prototype.mjs` checks the four-zone IM geometry, app rail, sub-navigation, feed list, chat header, message stream, composer, and source-backed side panels/modals.
- Layout tuning: `src/prototype/layoutTuning.ts` exposes adjustable page dimensions as CSS variables, and AI 编辑 mode exposes a `布局调节` panel for rail/feed/composer proportions without editing source-extracted component files or losing provenance markers.
- Message density: the default `知识官核心需求` stream now includes the reference-like consecutive self-message follow-up `沃尔沃的ai包多少钱`; browser validation verifies it is rendered as a compact GroupMessageLayout continuation without repeated avatar/name chrome, aligns to the previous self-message bubble, and keeps the source-backed AuthorizedSource footer outside the bubble.
- Active message state: the `感觉还差个 embedding 服务 😄` row now shows the source-backed MessageToolbar beside the bubble and the source-backed owner timestamp `许嘉明 昨天 23:54`, matching the active/hover row visible in the real reference screenshot. Both are marked as standalone reference screenshot projections, not production hover runtime reuse.
- Composer toolbar: the visible fourth composer control is now the source-backed screenshot entry (`ScreenShotButton.tsx#ScreenshotsOutlined`) like the real reference, while file upload remains source-backed through `更多添加 -> 文件` and the extracted upload reconfirm modal.
- Composer placeholder and frame: the default editor now shows `沟通时请保持“公开可接受”` through the extracted LarkEditor customPlaceholder contract, with the copy owned by Customer Profile conversation data. The default composer height is now 46px and browser validation measures editor/tool/send vertical centering so the right-bottom input frame does not regress into the deformed state rejected in review.
- Composer Chrome alignment: the browser gate now measures the actual `.chatMessages` and `.imComposer` rectangles. `.imComposer` must match chat message width, sit flush under `.chatMessages`, sit flush to `.imChatMain` bottom, keep `margin-bottom: 0`, stay sticky at the compact Chrome viewport bottom, and keep `.imComposerInput` flush inside the outer frame without the one-ring internal gap called out during review.
- Message stream scroll: the default message list scrolls to the latest conversation content on render and keeps vertical scrolling available when content overflows, covering the review comment that the whole conversation should support scrolling.
- Customer data swapping: `ImModule` is covered by a cloned Customer Profile test that swaps the selected conversation title, participant name/title/avatar, feed tag/digest, message text, and composer placeholder, proving the default IM shell consumes profile data rather than hardcoding the demo customer.
- Private customer data: `customers/demo-acme/` is the committable demo profile entry, while `customers/private/**` is gitignored except for `.gitkeep`; `src/prototype/customerDataPrivacy.test.ts` guards this split so real customer packs do not leak into committed demo data.
- Supporting modules: Group chat, Todo, and Profile now reuse the extracted IM chain or their own source-extracted support surfaces. Profile right tabs now preserve the desktop `Right.tsx` `Tabs`/`TabPane`/`activeKey` shape with local standalone state.

## Known Boundaries

- This is a standalone Vite prototype; it does not import or run the production Lark runtime.
- Customer avatars, customer app icons, names, feed labels, messages, Todo rows, Profile rows, and scenario content are local Customer Profile data and are marked as local adaptations.
- Production services such as Redux stores, native avatar URL resolution, search backends, real message sending, Todo APIs, Profile iframes, analytics, permissions, and modal service runtimes are intentionally not copied.
- Pixel-perfect native Feishu parity is still a human judgment. The automated gates prove structure/source provenance and catch known regressions; they do not replace visual acceptance.

## Human sign-off

Pending human reviewer decision: accept or request remaining polish.

To accept the redesign, the reviewer should explicitly approve both:

- `reference-contract.md` as the visual/fidelity contract.
- `prototype-screenshot.png` as credible enough for the intended customer-facing prototype use, given the documented standalone/runtime boundaries.
