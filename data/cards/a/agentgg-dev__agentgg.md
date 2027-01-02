# agentgg-dev/agentgg

⭐ 497 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/agentgg-dev/agentgg) · [官网](https://agentgg.dev/) · 组织维护

**面向开发者的 agentic SAST 扫描器：AI agent 审计代码与 PR diff**

agentgg 是一个 agentic SAST（静态应用安全测试）扫描器：agent 读取代码并推理，跟踪 import 与调用图，在报告前确认发现，而非传统的模式匹配。可扫描整个仓库或 git diff（用于 PR 审查），每次扫描先做快速 recon 阶段，中断的扫描可在重跑时恢复。扫描结果输出为 summary.md 与逐条发现的 markdown 文件，并带本地 web UI 查看器。需 Node.js 20+ 与一个模型提供商账号，live validation 需 Docker。当前处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 100+ 个 AI 安全 agent，以 markdown 文件定义 agent（YAML frontmatter + prompt 正文）
- 支持整仓扫描与 git diff 的 PR 式增量扫描，扫描可断点恢复
- agent 目录首次扫描时自动从 agentgg-agents 仓库下载，支持从事件报告生成可复用 agent
- 支持多种模型后端：Anthropic、OpenAI、Codex（ChatGPT 工作区登录）、AWS Bedrock、Google Vertex AI、OpenRouter、本地 Ollama

## 适用场景

- 对整个代码仓库做白盒安全扫描
- 在 CI/PR 流程中只扫描变更的 diff
- 用本地 Ollama 作为模型后端运行安全审计
- 把过去的安全事件报告转成可复用的检测 agent

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7: `agentgg` is an agentic SAST scanner. Its agents read your code and reason about it — they follow imports, check the
> L23: Requires Node.js 20+. You also need an account with one model provider — Anthropic, OpenAI API, Codex with a ChatGP

## 星数曲线

```mermaid
xychart-beta
    title "agentgg-dev/agentgg 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 473 --> 497
    line [475, 476, 478, 480, 481, 482, 483, 486, 487, 488, 491, 493, 494, 495, 495]
```

2026-12-04 475 → 2027-01-02 495（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0407d7f33f62` · [字段定义](../../DATASET.md)*
