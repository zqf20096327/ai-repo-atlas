# dharmeshgurnani/codeotter

⭐ 19 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/dharmeshgurnani/codeotter) · [官网](https://codeotter.io) · 个人维护

**自托管的 AI 代码评审工具：本地模型打分并设合并门槛**

CodeOtter 是一个自托管的 AI 代码评审系统：对 pull request 或本地未提交改动运行模型评审，输出 6 项 0-100 分评分和 9 个合并门槛判定，并按 AGENTS.md/CLAUDE.md 团队约定给出内联修复建议。支持 GitHub、GitLab、Gitea、Forgejo、Bitbucket、Azure DevOps 等平台（部分为 stub 测试状态）。可用本地 GGUF 模型离线运行、代码不出本机，也可接入 Anthropic、OpenAI、Sarvam 等托管 API。以 npm 包提供 CLI/TUI/MCP server，Web 应用可 Docker 部署或源码运行，需 Node 22.18+。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 项 0-100 评分与 9 个 yes/no 合并门槛，由 System 1 模型一次回答
- 本地 GGUF/CodeT5 模型一键下载，离线运行且无遥测
- 支持 GitHub/GitLab/Gitea/Forgejo/Bitbucket/Azure DevOps 多平台
- 提供 GitHub Action、CLI、终端 UI 与 MCP server 多种入口

## 适用场景

- 用本地模型在 air-gapped 环境做 PR 代码评审
- 在 CI 中对每个 pull request 自动更新评分卡评论
- 按团队 AGENTS.md 约定执行合并前门槛检查
- 通过 MCP 客户端（如 Claude Code）调用评审工具

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ### AI pull request review that runs on a local model. No API key, no per-seat bill.
> L7: **Self-hosted · GitHub, GitLab, Gitea, Forgejo, Bitbucket, Azure DevOps · 6 scores from 0 to 100 · 9 merge gates**
> L117: |Scores|Prose opinions|**6 scores from 0 to 100 + 9 merge gates from a System 1 model**|

## 星数曲线

```mermaid
xychart-beta
    title "dharmeshgurnani/codeotter 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 20
    line [10, 11, 13, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-02 10 → 2026-12-31 19（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ad86076f9dcb` · [字段定义](../../DATASET.md)*
