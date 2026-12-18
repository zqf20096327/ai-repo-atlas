# necoz-oss/changelog-bot

⭐ 54 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/necoz-oss/changelog-bot) · 个人维护

**为开发者用 Git 历史+LLM 自动生成 changelog 的 CLI 与 GitHub Action**

读取仓库的 commit 历史、PR 标题与 release notes，生成可发布的 changelog 条目，支持以 pull-request、文件写入或 stdout 三种方式交付，可作为 GitHub Action、可复用 workflow 或 CLI 运行。LLM 生成可选：接入 provider 可生成带语气润色的总结；无 API key 时回退到启发式确定性输出，provider 调用失败不阻塞发布。提供 dry-run、--check 漂移校验、版本冲突检测（exit 65）、--audience 受众过滤等机制。项目处于 v0.x 系列，接口可能在不通知的情况下变更。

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

- 支持 openai/anthropic/gemini/xai 四个 LLM provider，且可在无 key 时回退到确定性启发式输出
- 三种交付方式：开 PR、写入 CHANGELOG.md、stdout 输出
- dry-run 与 --check 漂移校验，冲突时以 exit code 65 失败而不覆盖
- --audience user 过滤出面向用户的变更类别

## 适用场景

- 在 CI 发布流程中自动生成并提交 changelog PR
- 无 API key 环境下用确定性输出维护 CHANGELOG.md
- 发布前 dry-run 预览并校验已提交的 changelog 是否过期

## 场景标签

 · 领域:开发者工具/DevOps 自动化

## 证据(README 行号)

> L7: `@nyaomaru/changelog-bot` 🤖 turns your Git history and release notes into a polished changelog entry (and optional P
> L13: - **Automated storytelling:** Combines commit history, PR titles, and release notes to produce human-ready changelo
> L77: |`--provider`|LLM provider (`openai`, `anthropic`, `gemini`, or `xai`)|`openai`|

## 星数曲线

```mermaid
xychart-beta
    title "necoz-oss/changelog-bot 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 34 --> 55
    line [35, 37, 38, 39, 40, 42, 43, 44, 45, 46, 47, 49, 50, 51, 52, 53, 54, 54]
```

2026-11-19 35 → 2026-12-18 54（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0af134ed0bbc` · [字段定义](../../DATASET.md)*
