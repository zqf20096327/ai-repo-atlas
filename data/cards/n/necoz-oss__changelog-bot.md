# necoz-oss/changelog-bot

⭐ 54 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/necoz-oss/changelog-bot) · 组织维护

**用 AI 从 Git 历史自动生成 changelog 的 CLI 与 GitHub Action**

读取仓库的 commit 历史、PR 标题与 release notes，生成新的 changelog 条目，输出目的地可选开 PR、写 CHANGELOG.md 或 stdout。LLM 接入为可选项，支持 OpenAI、Anthropic、Gemini、xAI 四个 provider；无 API key 时回落到确定性启发式输出。提供 dry-run、--check 漂移校验、重复版本冲突检测（exit 65）与 --audience 分类过滤。以 npm 包与 GitHub Action 分发，要求 Node.js 22.23.4+ 等特定版本。项目处于 v0.x 阶段，接口可能变更，建议固定版本。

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

- 结合 commit 历史、PR 标题与 release notes 生成 changelog 条目
- 可选接入 OpenAI/Anthropic/Gemini/xAI，无 key 时使用确定性启发式回落
- 提供 dry-run、--check 一致性校验与版本冲突检测（exit code 65）
- 支持 pull-request、file、stdout 三种输出目的地与 audience 过滤

## 适用场景

- 在 CI 中随发布流程自动生成 changelog 并开 PR
- 本地预览某次发布的 changelog 内容再决定是否写入
- 用 --check 校验仓库中 CHANGELOG 是否与提交内容一致

## 场景标签

 · 领域:开发者工具/发布自动化

## 证据(README 行号)

> L7: `@nyaomaru/changelog-bot` 🤖 turns your Git history and release notes into a polished changelog entry (and optional P
> L14: - **LLM superpowers (optional):** Connect OpenAI or Anthropic for tone-aware summaries or skip API keys entirely an
> L77: |`--provider`|LLM provider (`openai`, `anthropic`, `gemini`, or `xai`)|`openai`|

## 星数曲线

```mermaid
xychart-beta
    title "necoz-oss/changelog-bot 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 36 --> 55
    line [37, 38, 39, 40, 42, 43, 44, 45, 46, 47, 49, 50, 51, 52, 53, 54, 54]
```

2026-11-22 37 → 2026-12-21 54（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `43bb95686e64` · [字段定义](../../DATASET.md)*
