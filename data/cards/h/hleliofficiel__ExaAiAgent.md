# hleliofficiel/ExaAiAgent

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/hleliofficiel/ExaAiAgent) · 个人维护

**给开发与安全团队的 AI 渗透测试框架，自动发现并验证漏洞**

以多 agent 协作方式执行安全测试的 Python 框架：动态执行代码、发现漏洞并以 PoC 验证后输出报告，覆盖 web、API、云、容器与 LLM 目标。通过 LiteLLM 接入多家 LLM 提供商；工具在 Docker 沙箱内运行，内置 TargetScope 与命令防护等安全机制；提供 CLI/TUI、WebSocket 实时仪表盘、MCP server 接入，报告支持 SARIF/CSV/HTML，并可嵌入 CI/CD 流程做安全门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 协作编排，配 EvidenceStore 反幻觉证据锚定
- 99+ 集成安全工具与 64 个 prompt 模块，自动检测 GraphQL/WebSocket/OAuth 等攻击面
- CVE 情报整合 EPSS、CISA KEV、OSV 与 GitHub advisories
- exaai mcp 一条命令接入任意 MCP 客户端

## 适用场景

- 对自己的应用做自动化渗透测试并获取 PoC 证据
- 在 CI/CD 流水线中做安全门禁
- 漏洞赏金研究中的侦察与验证
- 云与 Kubernetes 配置安全审计

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L44: ExaAiAgent is an AI-powered security testing framework that runs like a penetration tester: it executes code dynami
> L52: - Multi-LLM support through LiteLLM: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, and any compatible provider
> L239: ExaAiAgent combines a multi-agent orchestration engine, a LiteLLM provider abstraction, a Docker sandbox runtime, 

## 星数曲线

```mermaid
xychart-beta
    title "hleliofficiel/ExaAiAgent 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 14 --> 34
    line [15, 19, 22, 27, 29, 31, 32, 33, 32, 31, 32, 33, 33]
```

2026-11-25 15 → 2026-12-24 33（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a77da5b9621f` · [字段定义](../../DATASET.md)*
