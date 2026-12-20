# apisec-inc/AI-Surface

⭐ 150 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/apisec-inc/AI-Surface) · [官网](https://apisec.ai) · 组织维护

**扫描代码库中 AI 攻击面的静态审计 CLI 与 MCP 服务器**

以本地静态分析方式映射代码库中的 AI 层：LLM 调用、agent、MCP 服务器、RAG/向量存储、模型网关、自托管运行时、provider 密钥与暴露它们的 HTTP API，生成 AI-BOM 并对高风险发现做 CI 门禁。每条发现带 confirmed/likely 判定，结果映射 OWASP LLM Top 10、EU AI Act、NIST AI RMF 与 ISO 42001。不执行代码、无网络调用、无需凭证，离线运行；通过 pipx/uvx 安装，可作 GitHub Action、pre-commit、MCP 服务器与 Claude Code hook 使用。深度代码级检测以 Python 和 TypeScript/JavaScript 为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八类 AI 攻击面检测：agent 框架、MCP 服务器、RAG、LLM SDK、API、模型网关、AI 基础设施、provider 密钥
- 本地静态分析，不执行代码、无网络调用、无遥测、无需 API key
- 可作 MCP 服务器接入 Claude Code/Cursor 等客户端，并提供 Claude Code 编辑后 hook 与修复确认
- 发现映射 OWASP LLM Top 10、EU AI Act、NIST AI RMF、ISO 42001，AI-BOM 可作治理证据

## 适用场景

- 在 PR 合入前为 AI 相关变更加安全门禁
- 为应用引入 agent/MCP/RAG 前评估新增攻击面
- 从源码构建 AI-BOM 与 AI 治理清单
- 在 Claude Code 编辑过程中即时提示新增的 AI 风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: `ai-surface` maps the AI attack surface in your codebase: LLM calls, agents, MCP servers, RAG/vector stores, model 
> L128: - **An MCP server.** `ai-surface mcp` exposes two tools to any MCP client (Claude Code, Cursor, Windsurf, Cline): 
> L167: `ai-surface` looks for eight categories of AI surface. Configuration files, provider keys, manifests, and specs ar

## 星数曲线

```mermaid
xychart-beta
    title "apisec-inc/AI-Surface 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 144 --> 151
    line [145, 146, 147, 148, 150, 150]
```

2026-11-21 145 → 2026-12-20 150（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c46ca9917e2a` · [字段定义](../../DATASET.md)*
