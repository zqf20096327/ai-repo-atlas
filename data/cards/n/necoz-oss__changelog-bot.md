# necoz-oss/changelog-bot

⭐ 46 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/necoz-oss/changelog-bot) · 组织维护

**为开发者用 AI 从 Git 历史自动生成更新日志的 CLI 与 GitHub Action**

读取仓库的 commit 历史、PR 标题与 release notes，生成格式化的 changelog 段落，并可通过 PR、文件或 stdout 三种方式交付。LLM 调用可选，支持 openai/anthropic/gemini/xai 作为 provider；无 API key 或调用失败时回退到基于 git log 的启发式确定性输出。提供 CLI、GitHub Action 与可复用 workflow 三种形态，支持 dry-run、--check 漂移校验、audience 过滤及从 PR/issue 证据提取 WHY 说明。处于 v0.x 阶段，接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可选接入 OpenAI/Anthropic/Gemini/xAI，无 key 时回退启发式确定性输出
- 输出目的地支持 pull-request/file/stdout，并提供 dry-run 与 --check 漂移校验
- --audience 过滤用户可见条目，--why 从 PR 与 issue 证据提取变更原因
- 以 GitHub Action、可复用 workflow 与 CLI 三种形态接入 CI

## 适用场景

- 发布版本时自动生成并提交 changelog PR
- CI 中校验已提交的 CHANGELOG 是否与生成结果一致
- 无 API key 环境下用启发式规则产出确定性 changelog

## 场景标签

 · 领域:开发者工具/CI 自动化

## 证据(README 行号)

> L7: `@nyaomaru/changelog-bot` 🤖 turns your Git history and release notes into a polished changelog entry (and optional P
> L14: - **LLM superpowers (optional):** Connect OpenAI or Anthropic for tone-aware summaries or skip API keys entirely an
> L77: |`--provider`|LLM provider (`openai`, `anthropic`, `gemini`, or `xai`)|`openai`|

## 星数曲线

```mermaid
xychart-beta
    title "necoz-oss/changelog-bot 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 32 --> 47
    line [33, 34, 35, 37, 38, 39, 40, 42, 43, 44, 45, 46, 46]
```

2026-11-08 33 → 2026-12-08 46（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `22918a867643` · [字段定义](../../DATASET.md)*
