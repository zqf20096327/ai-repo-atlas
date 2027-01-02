# aiconnai/agentshield

⭐ 25 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/aiconnai/agentshield) · [官网](https://aiconnai.github.io/agentshield/) · 组织维护

**给 AI agent 工具与 MCP 服务器做离线安全扫描的 Rust 引擎**

AgentShield 是一个离线运行的 Rust 静态安全扫描器，面向交付可调用工具的 AI agent 团队。它将 MCP、CrewAI、LangChain/LangGraph、GPT Actions、Cursor Rules 等 11 类框架/客户端配置归一化为统一 IR，通过跨函数污点分析检测命令注入、凭据外泄、SSRF、不安全文件访问、运行时装包与提示注入面；内置 37 条规则并支持 YAML 自定义规则、自动修复、MCP stdio/SSE 运行时反代。以 CLI、GitHub Action、VS Code 扩展、Python SDK、Rust 库形式分发，输出 console/JSON/SARIF/HTML 报告，100% 本地运行不上传源码。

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

- 11 类 agent 框架/客户端归一化 IR + 跨函数调用图污点分析
- 37 条内置规则与 YAML 声明式自定义规则引擎
- CLI / GitHub Action / VS Code 扩展 / Python SDK / Rust 库多种形态
- 输出 SARIF 与 HTML 报告，100% 离线运行

## 适用场景

- 把 MCP 服务器加入 Claude 配置前先扫描其工具代码
- 在 CI 中拦截 agent 扩展里的命令注入与凭据外泄
- 为团队搭建 CodeQL/Gitleaks/Semgrep 之外的 agent 专用检测层

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: AgentShield is an offline Rust security engine for teams shipping tool-enabled AI agents across the modern AI stack
> L25: AgentShield runs as a CLI, GitHub Action, VS Code extension, or Rust library. It operates 100% offline, keeping sou
> L31: |Scanner surface|Normalizes 11 framework/client families into one IR: MCP, OpenClaw, Hermes Agent, CrewAI, LangChai

## 星数曲线

```mermaid
xychart-beta
    title "aiconnai/agentshield 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-03 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8872d8c7f6a2` · [字段定义](../../DATASET.md)*
