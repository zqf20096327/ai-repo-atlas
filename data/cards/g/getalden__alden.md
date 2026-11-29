# getalden/alden

⭐ 94 · TypeScript · Apache-2.0 · 推送 2026-10-25 · [GitHub](https://github.com/getalden/alden) · [官网](https://getalden.dev) · 个人维护

**本地运行的 PR 评审助手：排序待审队列并生成评审要点**

命令行与桌面工具，读取 GitHub 上等待你评审的 PR，按优先级排序成队列，并对每个 PR 运行检查（密钥、迁移、公共签名、依赖、测试、敏感路径、CI），针对 9 种语言构建代码图，列出 diff 之外仍在调用被改动代码的调用方。可配置 Anthropic/OpenAI API key 或本地 Ollama 模型生成变更摘要；支持在界面内写评论并发送为 GitHub 评审，按你的反馈调整排序。数据存于本地 ~/.alden。目前仅支持 GitHub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按阻塞/等待/风险排序待审 PR 队列并说明排序理由
- 对 9 种语言构建代码图，标出 diff 外仍被调用的改动
- 检查项反馈学习与本地记忆库（~/.alden/alden.db）
- 提供 Claude Code 插件与 MCP 工具接口

## 适用场景

- 快速决定今天先评审哪些 PR
- 审 PR 前看哪些改动点需要人工细看
- 在不离开终端的情况下写并发送 GitHub 评审

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: The review companion that knows what you look for. Alden ranks the PRs waiting on you, shows what the diff doesn't (
> L50: `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` works too), the review also asks a model what the change
> L127: Alden uses your own model account. The default is Claude Sonnet via an Anthropic API key, capped at $0.50 per revi

## 星数曲线

```mermaid
xychart-beta
    title "getalden/alden 星数(近 4 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-27", "2026-11-29"]
    y-axis "stars" 93 --> 99
    line [98, 96, 94, 94]
```

2026-10-27 98 → 2026-11-29 94（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a887f008aed9` · [字段定义](../../DATASET.md)*
