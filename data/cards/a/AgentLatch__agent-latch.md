# AgentLatch/agent-latch

⭐ 17 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/AgentLatch/agent-latch) · 组织维护

**本地运行的 AI Agent 代码安全扫描器与 MCP 流量监控工具**

AgentLatch 在运行前对 AI Agent 项目做静态扫描：解析代码、提示词、清单文件（不执行被检代码），以静态规则与污点分析报告风险模式，映射到 OWASP Agentic ASI01–ASI10，输出文本/JSON/SARIF 与 HTML 报告；运行时通过代理置于 Agent 与 MCP 服务器之间记录工具流量（密钥掩码）、比对工具基线，并以哈希链账本提供防篡改验证。全部本地运行，不阻断调用；自述为早期概念验证，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 静态扫描不执行代码，支持 SARIF/JSON/HTML 输出与退出码门控
- 运行时代理记录 MCP 工具流量并按模式掩码密钥（预览）
- 哈希链防篡改账本可验证日志未被改动
- 支持 pre-commit、GitHub Actions 集成与 PR 增量扫描

## 适用场景

- 在运行前检查自己 Agent 项目中的提示词注入与密钥泄露风险
- 在 CI 中对 PR 里涉及 Agent 代码的改动做安全门控
- 记录并审计 Agent 对 MCP 工具的实际调用内容

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: # AgentLatch — Local-First AI Agent Security Scanner and MCP Traffic Monitor
> L32: 1. **Static scan:** reads an agent project's code, prompts and manifests before anything runs, and reports risky pa
> L183: **What it does:** `agent-latch-runtime` sits between an AI agent and an MCP server and records what the agent asks

## 星数曲线

```mermaid
xychart-beta
    title "AgentLatch/agent-latch 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-31"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-01 13 → 2026-12-31 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ff6eaf9fc936` · [字段定义](../../DATASET.md)*
