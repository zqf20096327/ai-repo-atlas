# slax-lab/slax-reader

⭐ 85 · TypeScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/slax-lab/slax-reader) · [官网](https://slax.com/reader/) · 组织维护 · 中文 README

**开源 AI 稍后读应用：保存网页、划线并讨论**

开源的稍后读（read-it-later）应用，提供网页保存、永久快照、AI 阅读辅助（大纲、摘要、上下文问答）与划线注释分享讨论功能。以 monorepo 形式发布 Web 前端、Chrome/Edge 浏览器扩展、iOS/Android 应用、CLI 与基于 Cloudflare Workers 的 API 服务，支持开发者自托管；开发流程通过 pnpm 调度器组织，preflight 命令检查 Node.js/pnpm 运行时与模块状态。许可为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保存页面生成永久快照，原链接失效后仍可阅读
- AI 阅读辅助：大纲、摘要与阅读中上下文问答
- 划线注释与链接分享讨论功能
- Web/扩展/移动端/CLI/API 的 monorepo，支持自托管

## 适用场景

- 把网页保存下来稍后阅读并生成快照
- 阅读时让 AI 生成大纲摘要或就地提问
- 对文章段落划线并分享给他人参与讨论
- 自托管一套稍后读服务

## 场景标签

`文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: Open-source, AI-powered read-it-later — save web pages, highlight, and discuss.
> L20: - **AI reading aids** — outlines, summaries, and in-context answers while you read.
> L32: |`apps/api`|API server (Cloudflare Workers: Core, Edge, AI and Browser)|

## 星数曲线

```mermaid
xychart-beta
    title "slax-lab/slax-reader 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-30"]
    y-axis "stars" 82 --> 86
    line [83, 84, 83, 84, 85, 85]
```

2026-10-28 83 → 2026-11-30 85（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d1ccab82e2a8` · [字段定义](../../DATASET.md)*
