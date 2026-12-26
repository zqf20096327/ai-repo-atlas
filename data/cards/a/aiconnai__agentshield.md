# aiconnai/agentshield

⭐ 25 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/aiconnai/agentshield) · [官网](https://aiconnai.github.io/agentshield/) · 组织维护

**离线扫描 AI agent 工具与 MCP 服务器的安全风险**

以 Rust 编写的离线安全扫描器，面向交付可调用工具的 AI agent 的团队。将 MCP、CrewAI、LangChain/LangGraph、GPT Actions、Cursor Rules 等 11 类框架/客户端配置归一化为统一 IR，用调用图污点分析检测命令注入、凭据外泄、SSRF、不安全文件访问与运行时装包等问题；含 37 条内置规则与 YAML 自定义规则、自动修复、MCP stdio/HTTP 代理形式的运行时防护。以 CLI、GitHub Action、VS Code 扩展、Python SDK、Rust 库形式提供，输出 JSON/SARIF/HTML。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 类框架/客户端归一化为统一 IR，跨函数调用图污点分析（Python/TypeScript）
- 37 条内置规则加声明式 YAML 自定义规则引擎，支持 agentshield fix 自动修复
- MCP stdio 与 HTTP/SSE 流的反向代理运行时防护，可脱敏泄露的密钥
- 100% 离线运行，输出 SARIF/JSON/HTML，可集成 GitHub Code Scanning

## 适用场景

- 发布或安装 MCP 服务器前扫描其工具代码风险
- 在 CI 中拦截命令注入、凭据外泄等 agent 工具问题
- 为 Claude/Cursor 等 agent 配置仓库做上线前安全检查

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: AgentShield is an offline Rust security engine for teams shipping tool-enabled AI agents across the modern AI stack
> L25: AgentShield runs as a CLI, GitHub Action, VS Code extension, or Rust library. It operates 100% offline, keeping sou
> L31: |Scanner surface|Normalizes 11 framework/client families into one IR: MCP, OpenClaw, Hermes Agent, CrewAI, LangChai

## 星数曲线

```mermaid
xychart-beta
    title "aiconnai/agentshield 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-26"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-27 23 → 2026-12-26 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `856a5ed64385` · [字段定义](../../DATASET.md)*
