# AgentLatch/agent-latch

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AgentLatch/agent-latch) · 组织维护

**本机运行的 AI agent 安全扫描器与 MCP 流量监控工具**

面向 AI agent 项目开发者的安全工具，覆盖三个环节：静态扫描（解析项目代码、提示词与清单文件，检测提示注入、过度授权工具、密钥泄露等风险模式，不做污染传播分析之外的执行）、运行时监控（作为代理置于 agent 与 MCP 服务器之间，记录工具调用并对敏感值脱敏，对比工具列表基线）、以及哈希链防篡改日志。输出文本/JSON/SARIF 与 HTML 报告，映射 OWASP Agentic Top 10。全程本地运行，不做阻断。需 Python 3.11+。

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

- 静态扫描解析源文件但从不执行被检代码
- 运行时代理记录 MCP 工具流量并按模式脱敏密钥
- 哈希链账本使被修改或删除的日志在验证时暴露
- 集成 pre-commit、GitHub Actions 并输出 SARIF

## 适用场景

- 在运行前扫描 agent 项目中的提示注入与密钥泄露风险
- 在 PR 流程中对风险变更让 CI 检查失败
- 记录并审计 agent 对 MCP 工具的调用行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: # AgentLatch — Local-First AI Agent Security Scanner and MCP Traffic Monitor
> L10: **Find selected security risks in AI-agent projects before you run them, and see what your agent does with its MCP 
> L32: 1. **Static scan:** reads an agent project's code, prompts and manifests before anything runs, and reports risky pa

## 星数曲线

```mermaid
xychart-beta
    title "AgentLatch/agent-latch 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-28"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-11-29 13 → 2026-12-28 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `cc93c2be545a` · [字段定义](../../DATASET.md)*
