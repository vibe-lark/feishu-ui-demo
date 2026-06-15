# Feishu Prototype

独立运行的飞书客户场景原型仓库。当前默认第一屏是高可信飞书 IM 群聊界面，辅助模块包括单聊、Todo、个人信息；客户差异通过结构化 Customer Profile、头像/应用图标包和 Scenario Script 管理。

## 交接入口

新接手的人先读这几个文件：

- `.scratch/high-fidelity-feishu-im-redesign/REVIEW-HANDOFF.md`：评审入口、打开方式、当前验收状态。
- `.scratch/high-fidelity-feishu-im-redesign/completion-readiness-audit-2026-05-31.md`：当前完成度、证据、剩余人工判断。
- `.scratch/high-fidelity-feishu-im-redesign/reference-contract.md`：默认 IM 截图的视觉/结构合同。
- `.scratch/high-fidelity-feishu-im-redesign/final-review.md`：完整评审说明和已覆盖的历史拒绝项。
- `src/extracted/feishu/README.md`：所有从 desktop 抽取的 Feishu source slice 索引。

## 运行

```bash
pnpm install
pnpm dev
```

打开 `http://127.0.0.1:5173/`。本仓库是独立 Vite app，不接入 Lark runtime，也不从 `/Users/bytedance/Documents/desktop` 做运行时 import。

## 验证

```bash
pnpm validate:review
```

这个总门禁会依次执行：

- `pnpm validate:source`：校验抽取层 `@source`、`@extraction`、`@adaptation` 头，以及 source 文件在 `/Users/bytedance/Documents/desktop` 中存在；同时拒绝运行时代码直接 import desktop workspace。
- `pnpm test`：单测/组件测试/文档交接 artifact 检查。
- `pnpm typecheck`
- `pnpm build`
- `pnpm validate:prototype`：用 Playwright/Chrome 生成并验证 `prototype-screenshot.png`、`todo-screenshot.png`、`profile-screenshot.png`。

已知构建输出只有 Vite chunk-size warning，不作为当前阻塞。

## 架构边界

- `src/extracted/feishu/`：source-backed Feishu 前端切片。这里的文件必须保留 source/adaptation 说明，不能当普通手写样式随意改。
- `src/modules/`：IM、群聊、单聊、Todo、个人信息页面装配层。
- `src/data/`：demo Customer Profile、头像、应用图标等客户可替换数据。
- `src/prototype/`：脚本引擎、布局调节、验证合同和交接 artifact 测试。
- `scripts/validate-prototype.mjs`：浏览器级回归门禁，覆盖默认视觉结构、source markers、交互和历史 review comment。

原则：可以参考 `/Users/bytedance/Documents/desktop` 作为 source evidence，但不能让原型运行时依赖 desktop repo。

## 数据分层

- `customers/demo-acme/`：可提交的脱敏演示客户数据。
- `customers/private/`：本地真实客户数据，已被 `.gitignore` 忽略。

客户可替换内容优先进入 Customer Profile，不要散落硬编码到组件里。默认演示头像和本地应用图标是客户数据适配，不能声明为飞书源码复用。

## 当前状态

截至 2026-05-31，本项目适合交给下一个人继续做视觉验收和增量修复：代码、source 边界、验证脚本和 review pack 都已经可复查。剩余风险不是“项目没人能接”，而是人工仍需判断 `prototype-screenshot.png` 是否已经达到客户演示所需的飞书感。
