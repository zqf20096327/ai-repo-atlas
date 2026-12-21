# aiconnai/agentshield

⭐ 25 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/aiconnai/agentshield) · [官网](https://aiconnai.github.io/agentshield/) · 组织维护

**离线扫描 AI agent 工具与 MCP 服务器的 Rust 安全检测器**

面向发布工具型 AI agent 的团队：将 MCP、CrewAI、LangChain/LangGraph、GPT Actions、Cursor Rules 等 11 类框架配置归一化为统一 IR，用静态污点分析与 37 条内置规则检测命令注入、凭据外泄、SSRF、不安全文件访问与运行时装包问题；支持 YAML 自定义规则、自动修复及 MCP stdio/HTTP 流的运行时检查代理。完全离线运行，以 CLI、GitHub Action、VS Code 扩展、Rust/Python 库形式分发，输出 JSON/SARIF/HTML 报告。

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

- 11 类 agent 框架/客户端适配归一化为统一 IR
- Python/TypeScript 跨函数调用图污点分析
- 37 条内置规则 + YAML 自定义规则引擎
- MCP stdio/HTTP/SSE 运行时代理，实时检查工具调用并遮蔽泄密文本

## 适用场景

- 把第三方 MCP 服务器加进 Claude 配置前先做安全扫描
- CI 中对 agent 工具仓库做门禁扫描并上传 SARIF 到 GitHub Code Scanning
- 用 pre-commit 钩子在提交前拦截带风险的工具代码
- 为团队生成组合 CodeQL/Gitleaks/Semgrep 的 GitHub Actions 安全工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: AgentShield is an offline, high-performance Rust security engine for teams shipping tool-enabled AI agents across t
> L25: AgentShield runs as a CLI, GitHub Action, VS Code extension, or Rust library. It operates 100% offline, keeping sou
> L35: |Runtime Guard|Reverse proxy for MCP stdio and HTTP/SSE streams inspecting tool calls in real time and redacting le

## 星数曲线

```mermaid
xychart-beta
    title "aiconnai/agentshield 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-21"]
    y-axis "stars" 20 --> 26
    line [21, 23, 24, 25, 25]
```

2026-11-22 21 → 2026-12-21 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8334c7d63ad4` · [字段定义](../../DATASET.md)*
