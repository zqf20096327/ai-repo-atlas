# udecode/plate

⭐ 16,753 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/udecode/plate) · [官网](https://platejs.org) · 组织维护 · 中文 README

**给 React/前端开发者提供带 AI 能力的文档编辑器 SDK**

以零依赖 TypeScript 包（platejs）发布的富文本编辑器 SDK，通过子路径提供浏览器、React、服务端与 edge 运行时挂载方式；插件系统覆盖分页、修订建议与评论、本地优先离线同步（IndexedDB/OPFS/SQLite oplog）及 Markdown/HTML/DOCX 双向转换。AI 部分以 platejs/ai 子包提供选区上下文、草稿提案、流式编辑与编辑器 agent 工具。UI 组件经 shadcn CLI 复制进应用；另有 Pro/Business 版本的 Space、Paper、Agent 产品线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 100,241 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)

## 能力要点

- 零根运行时依赖的 headless 插件核心，支持浏览器/React/服务端/edge 子路径
- AI 工作流：选区上下文、草稿提案、流式编辑与编辑器 agent 工具（platejs/ai）
- 文档编解码：Markdown、HTML、Word DOCX 的双向导入导出
- 本地优先离线同步与实时多人服务端（platejs/sync）

## 适用场景

- 在 React 应用中搭建支持协作与修订的富文本编辑器
- 在编辑器内集成 AI 草稿生成与流式改写
- 需要 Markdown/DOCX 导入导出的内容编辑场景

## 场景标签

 · 领域:前端开发工具/编辑器组件

## 证据(README 行号)

> L3:  The document editor SDK with collaboration, AI, and shadcn/ui.
> L24: - **AI workflows:** Selection context, draft proposals, streaming edits, and editor agent tools in `platejs/ai`.
> L26: - **Copy-owned shadcn/ui:** Add editable toolbars, menus, and kits directly into your app with the shadcn CLI.

## 星数曲线

```mermaid
xychart-beta
    title "udecode/plate 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16726 --> 16755
    line [16728, 16730, 16734, 16737, 16744, 16747, 16746, 16750, 16747, 16746, 16747, 16749, 16751, 16748, 16749, 16751, 16750, 16753]
```

2026-12-03 16,728 → 2027-01-01 16,753（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4f56e7b28d81` · [字段定义](../../DATASET.md)*
