# necoz-oss/changelog-bot

⭐ 54 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/necoz-oss/changelog-bot) · 个人维护

**给开发者用 AI 从 Git 历史自动生成 changelog 的 CLI 与 GitHub Action**

一个 Node.js CLI 与 GitHub Action，读取仓库的提交历史、PR 标题与 release notes，生成分类的 changelog 条目，并可通过 pull-request、文件或 stdout 三种方式交付。LLM 调用为可选：接入 OpenAI/Anthropic 等生成语气化摘要，也可在无 API key 时退回基于 git log 的启发式确定性输出。提供 --check 漂移校验、dry-run 预览、audience 过滤及可选的 WHY 备注抽取（含置信度门槛与长度预算限制）。项目处于 v0.x 系列，接口可能在不通知的情况下变更。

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

- 结合 commit 历史、PR 标题与 release notes 生成分类的 changelog 条目
- 无 API key 时退回启发式确定性输出，LLM 失败不阻塞发布
- 输出目的地支持 pull-request / 文件 / stdout，含 dry-run 与 --check 漂移校验
- 可选 WHY 备注：从 PR 与 issue 证据抽取，含置信度门槛与字符预算限制

## 适用场景

- 在 CI 中每次发版自动生成并提交 changelog 更新 PR
- 为面向用户的 release notes 过滤掉 docs/test/chore 类条目
- 校验已提交的 CHANGELOG.md 与实际生成内容是否一致

## 场景标签

 · 领域:开发者工具/版本发布自动化

## 证据(README 行号)

> L7: `@nyaomaru/changelog-bot` 🤖 turns your Git history and release notes into a polished changelog entry (and optional P
> L14: - **LLM superpowers (optional):** Connect OpenAI or Anthropic for tone-aware summaries or skip API keys entirely an
> L77: |`--provider`|LLM provider (`openai`, `anthropic`, `gemini`, or `xai`)|`openai`|

## 星数曲线

```mermaid
xychart-beta
    title "necoz-oss/changelog-bot 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 34 --> 55
    line [35, 37, 38, 39, 40, 42, 43, 44, 45, 46, 47, 49, 50, 51, 52, 53, 54, 54]
```

2026-11-18 35 → 2026-12-17 54（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5c72e9a70b8e` · [字段定义](../../DATASET.md)*
