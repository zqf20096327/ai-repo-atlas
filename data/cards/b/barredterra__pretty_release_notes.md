# barredterra/pretty_release_notes

⭐ 39 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/barredterra/pretty_release_notes) · 个人维护

**开源发布者工具：把 GitHub 自动发布说明改写成用户可读句子**

读取仓库的 GitHub 自动生成 release notes，调用 LLM 将技术性 PR 标题改写为面向用户的句子，并自动排除 chore/ci/refactor 等非用户可见变更、同版本内被 revert 的 PR 以及机器人作者。提供 CLI、Python 库与 GitHub Action 三种使用方式；摘要缓存于 SQLite 以避免重复 API 调用；每个仓库可通过 .github/pretty-release-notes.toml 自定义 prompt、过滤规则与分组标题。需要 LLM 提供商的 API key 与 GitHub token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 将 PR 标题转为用户友好句子，缓存避免重复调用
- 自动过滤非用户可见变更、被 revert 的 PR 与 bot 作者
- CLI、Python 库、GitHub Action 三种使用模式
- 仓库内 TOML 文件定义 prompt、过滤器与分组标题

## 适用场景

- 为开源项目发布版本时生成用户可读的变更说明
- 在 GitHub Actions 中发布 release 时自动改写说明
- 用 preview 命令对单个 PR 调试 prompt 与模型

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L1: Turn GitHub's auto-generated release notes into human-readable sentences.
> L13: - **AI-Powered Summaries** - Converts technical PR titles into clear, user-friendly sentences
> L21: - **Multi-Mode Architecture** - Use as CLI tool or Python library

## 星数曲线

```mermaid
xychart-beta
    title "barredterra/pretty_release_notes 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-27 39 → 2026-12-26 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `af48f237aa28` · [字段定义](../../DATASET.md)*
