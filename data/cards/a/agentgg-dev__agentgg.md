# agentgg-dev/agentgg

⭐ 493 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/agentgg-dev/agentgg) · [官网](https://agentgg.dev/) · 组织维护

**面向开发者的 agentic SAST 代码安全扫描器**

命令行形式的 agentic SAST 扫描器：agent 读取代码、追踪 import、检查调用图并在报告前确认发现，而非传统模式匹配。可扫描整个仓库或 git diff（PR 审查），扫描前先做 recon 摸底，中断后可断点续扫，输出 markdown 报告与本地 Web 查看器。通过 npm 安装，需 Node.js 20+，须接入一个模型提供商；live validation 需要 Docker。README 声明处于 beta 阶段。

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

- 100+ AI 安全 agent，agent 定义为单个 markdown 文件，可自行编写
- 支持整仓扫描与 git diff 的 PR 式增量扫描，中断可续扫
- 支持多种模型提供商（含本地 Ollama 与 Codex workspace 登录）
- agentgg create 可将事故报告转化为可复用 agent

## 适用场景

- 对整个代码仓库运行安全扫描
- 在 CI 中审查 PR 的代码变更
- 把历史漏洞事故报告沉淀为可复用的检测 agent

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7: `agentgg` is an agentic SAST scanner. Its agents read your code and reason about it — they follow imports, check the
> L25: Requires Node.js 20+. You also need an account with one model provider — Anthropic, OpenAI API, Codex with a ChatGP

## 星数曲线

```mermaid
xychart-beta
    title "agentgg-dev/agentgg 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 471 --> 495
    line [473, 474, 475, 476, 478, 480, 481, 482, 483, 486, 487, 488, 491, 493, 493]
```

2026-11-27 473 → 2026-12-26 493（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e6b887004cd3` · [字段定义](../../DATASET.md)*
