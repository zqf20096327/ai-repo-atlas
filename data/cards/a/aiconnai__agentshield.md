# aiconnai/agentshield

⭐ 25 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/aiconnai/agentshield) · [官网](https://aiconnai.github.io/agentshield/) · 组织维护

**给 AI Agent 工具与 MCP 服务器的离线安全扫描器**

Rust 编写的离线静态安全扫描引擎，扫描 MCP 服务器、CrewAI、LangChain/LangGraph、GPT Actions、Cursor Rules 等 11 类框架/客户端的 agent 工具代码，检测命令注入、凭据外泄、SSRF、不安全文件访问、运行时装包与依赖卫生问题，声称典型 MCP 服务器扫描耗时低于 50ms。提供 CLI、GitHub Action、VS Code 扩展、Python SDK、pre-commit hook 与 Rust 库多种形态，输出 console/JSON/SARIF/HTML 报告，全程本地运行不上传源码。面向需要发布或接入 agent 工具的团队。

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

- 原生适配 11 类 agent 框架，归一化为统一 IR 后做跨函数污点分析
- 37 条内置规则加 YAML 自定义规则引擎，支持 auto-fix 与 VS Code 快速修复
- 运行时 Reverse Proxy 检查 MCP stdio/HTTP-SSE 工具调用并脱敏泄漏密钥
- 100% 离线运行，输出 SARIF 对接 GitHub Code Scanning

## 适用场景

- 在把 MCP 服务器加入 Claude/Cursor 配置前扫描其风险
- CI 中阻止含命令注入或凭据外泄的 agent 工具合入
- 给发布前的 agent 工具仓库做依赖与来源审计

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
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-28"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-29 23 → 2026-12-28 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3e455b66cd2a` · [字段定义](../../DATASET.md)*
