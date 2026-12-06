# barredterra/pretty_release_notes

⭐ 39 · Python · MIT · 推送 2026-11-15 · [GitHub](https://github.com/barredterra/pretty_release_notes) · 个人维护

**把 GitHub 自动生成的发布说明改写为可读句子的 CLI/库/API 工具**

读取 GitHub 自动生成的 release notes，用 LLM 将技术性 PR 标题改写为面向用户的句子，并结合 PR 描述、关联 issue 与代码 diff 生成摘要。内置过滤（排除 chore/ci/refactor 等非用户可见变更）、同版本内 revert 检测、backport 复用原 PR 摘要、摘要缓存避免重复 API 调用、按提交类型或产品区域分组、贡献者署名（排除 bot）。支持 CLI、Python 库、REST API 三种形态，并可经 cron 轮询新发布自动生成。默认提示词面向 ERPNext/Frappe 项目，其他项目需自设 prompt_path。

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

- 用 LLM 将 PR 标题改写为用户可读句子，融合 PR 描述/issue/diff 上下文
- 过滤非用户可见变更、检测 revert、backport 复用原摘要
- CLI / Python 库 / REST API 三种使用形态，带缓存降低 API 调用
- 支持轮询新发布自动生成并可为 PR 添加发布标签与评论

## 适用场景

- 为开源项目发布生成用户可读的更新说明
- 定时监控多个仓库的新 release 并自动改写说明
- 按产品区域或变更类型组织大型版本的发布说明

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: - **AI-Powered Summaries** - Converts technical PR titles into clear, user-friendly sentences
> L1: Turn GitHub's auto-generated release notes into human-readable sentences.
> L69: The configuration file uses TOML format with sections for GitHub credentials, LLM settings, database caching, and f

## 星数曲线

```mermaid
xychart-beta
    title "barredterra/pretty_release_notes 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-21", "2026-12-06"]
    y-axis "stars" 37 --> 41
    line [38, 40, 39, 39]
```

2026-11-06 38 → 2026-12-06 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6a05213fc71d` · [字段定义](../../DATASET.md)*
