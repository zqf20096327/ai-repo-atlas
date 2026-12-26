# aiconnai/agentshield

⭐ 25 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/aiconnai/agentshield) · [官网](https://aiconnai.github.io/agentshield/) · 组织维护

**离线扫描 AI agent 工具与 MCP 服务器的 Rust 安全扫描器**

面向发布工具型 AI agent 的团队：将 11 类框架/客户端（MCP、CrewAI、LangChain/LangGraph、GPT Actions、Cursor Rules 等）归一化为统一 IR，用 37 条内置规则加 YAML 自定义规则做跨函数污点分析，检出命令注入、凭据外泄、SSRF、不安全文件访问等问题；提供自动修复、MCP 代理运行时守卫，以 CLI、GitHub Action、VS Code 扩展、Rust 库形式分发，100% 离线运行，输出 JSON/SARIF/HTML 报告。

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

- 11 类框架归一化为统一 IR 的静态扫描，典型 MCP 服务器扫描 <50ms
- Python/TypeScript 跨函数调用图污点分析，37 条内置规则 + YAML 自定义规则
- MCP stdio/HTTP-SSE 反向代理运行时守卫，检查工具调用并脱敏
- 提供 `agentshield fix` 自动修复与 VS Code 快速修复

## 适用场景

- 把 MCP 服务器加入 Claude 配置前先做安全扫描
- CI 中拦截会执行命令或外泄凭据的 agent 工具代码
- 配合 CodeQL/Gitleaks/Semgrep 组成 agent 专项安全流水线
- 发布 MCP server 前检查依赖与 provenance

## 场景标签

`网络安全` · 领域:学习与行业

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cc92e1fa085c` · [字段定义](../../DATASET.md)*
